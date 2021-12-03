# Despliegue

En esta sección de describe el despliegue de la aplicación en cada ambiente.

## Componentes del sistema
El siguiente diagrama muestra los distintos componentes que integran la solución, las relaciones
entre ellos y las relaciones con servicios externos.

![Components](images/deploy/deploy-testing.svg)

Estos componentes son ejecutados dentro de los distintos entornos, concretamente contamos con los siguientes:
* Testing (https://beta.avaldao.com)  
  Es utilizado para probar nuevas features tan pronto como son desarrolladas.  
* Producción (https://avaldao.org)  
  Utilizado por los usuarios de la plataforma y debe ser lo más estable posible.

Los mismos se ejecutan en máquinas virtuales proporcionadas por algún proveedor de infraestructura como servicio (IaaS). Actualmente estamos utilizando [Digital Ocean](https://www.digitalocean.com/), pero es relativamente sencillo moverse a otros. Se utilizan distintas máquinas virtuales para mejorar aislamiento entre los mismos.

Dentro de estas máquinas virtuales utilizamos docker y docker-compose para las distintas partes de la solución, evitando asi posibles conflictos de dependencias y facilitando la migración a otros distintos proveedores. 
El siguiente diagrama muestra la relación entre los dominios expuestos en cada ambiente, y los contenedores o procesos encargados de implementarlos.  
![Deploy](images/deploy/avaldao-components.png)

A continuación se detallan cuestiones de funcionamiento de los dos ambientes antes mencionados.

## Testing (https://beta.avaldao.com)
El ambiente de testing cuenta con los siguientes dominios:
https://beta.avaldao.com
https://feathers.beta.avaldao.com

El servicio de feathers es implementado mediante un contenedor. Anteriormente existian contenedores para la dapp y mongodb, pero se reemplazaron de la siguiente manera:
* La **dapp** se construye de la forma especificada en [React Production Build](https://reactjs.org/docs/optimizing-performance.html#use-the-production-build). Se genera de esta forma un directorio de recursos estáticos que podemos servir con cualquier servidor web, en nuestro caso utilizamos Nginx.
* La instancia local de **mongodb**, fue reemplazada mediante el uso de servicio [Mongo Atlas](https://www.mongodb.com/cloud/atlas), esto nos permite liberar recursos dentro de las VMs, mientras que mejora la disponibilidad.

El servicio de usuarios utilizado es proporcionado por el ambiente de testing de give4forest y se encuentra en: https://feathers.beta.give4forest.org/

El nodo *IPFS* se utiliza como Gateway de la *Dapp* en el browser. Para asegurar la persistencia de los recursos almacenados en IPFS se utiliza el servicio de Pinning de *Pinata*. Se utiliza como gateway https://give4forest.org/ipfs/.

No se cuenta con un nodo propio de la Blockchain de *RSK*, sino que se utiliza el nodo público de la red *Testnet* accesible desde https://public-node.testnet.rsk.co.

### Feathers

La ejecución de Feathers debe realizarse de la siguiente manera:

```
docker run --name avaldao-feathers -v /etc/avaldao/feathers/default.json:/usr/src/app/config/default.json:rw -v /etc/avaldao/feathers/.env:/usr/src/app/.env:rw -v /etc/avaldao/feathers/.env:/usr/src/app/config/.env:rw -p 7030:3030/tcp --net avaldao_default --restart always --expose 3030/tcp -e 'NODE_VERSION=10.21.0' -e 'YARN_VERSION=1.22.4' -d acdi/avaldao-feathers:latest
```

Para reinicar el contenedor de Feathers, debe ejecutarse lo siguiente:

```
docker restart avaldao-feathers
```

### Despliegue de nuevas versiones en testing
Los repositorios de la dapp y feathers cuentan con [actions](https://github.com/features/actions) que automatizan el proceso de generación de nuevas imágenes y el despliegue en algunos casos.  
En el caso de la *dapp*, los **push sobre la rama master** disparan un action que se encarga de armar el build de testing y dejarlo disponible en https://beta.avaldao.com. Es importante que las variables de entorno del archivo *envs/testing.env* que se encuentra en el repositorio de la dapp, se encuentren actualizadas, ya que las mismas se utilizan en el momento de la construcción de los archivos a servir.

En el caso de *feathers*, los **push sobre la rama master** disparan un action que crea una nueva imagen del contenedor para *acdi/avaldao-feathers:latest*. La imagen es subida automáticamente a dockerhub, pero para actualizar la versión en la máquina virtual es necesario ejecutar lo siguiente ``docker pull acdi/avaldao-feathers:latest`` y volver a ejecutar el contenedor a partir de la nueva imagen. También puede ser necesario actualizar las versiones dentro de los archivos de docker-compose.  

Para comprobar que versión de la dapp es la que se está utilizando actualmente, se puede consultar el siguiente link: https://beta.avaldao.com/version.html

## Producción (https://avaldao.com)
En el caso de producción, los subdominios disponibles son los siguientes:

https://avaldao.com           
https://feathers.avaldao.com

### Despliegue de nuevas versiones en producción 
Los repositorios de la dapp y feathers cuentan con actions que facilitan el despliegue de nuevas versiones para el ambiente productivo.  

En el caso de la dapp, existe un action que se ejecuta cuando se agregan nuevos tags de la forma [0-9]+.[0-9]+.[0-9]+. El mismo se encarga de generar el build de React con la configuración del ambiente productivo (esto incluye la dirección del smart contract en RSK Mainnet) y de dejarlo disponible en el servidor de producción en un directorio cuyo nombre es igual al tag utilizado. 
Luego tenemos un link simbólico (*/home/deployer/dapp*) que usamos para especifiar la versión que queremos que usar.  
Al no sobreescribir el directorio con la versión previa, tenemos la posibilidad de realizar un rollback si algo salio mal.

En el caso de feathers, existe un actions que se ejecuta al crear tags de la forma [0-9]+.[0-9]+.[0-9]+
Este se encarga de generar y subir a dockerhub imagenes con los tags utilizados en el repositorio.
A modo de ejemplo, una imagen generada por este action será de la forma: *acdi/avaldao-feathers:1.0.0* 

Actualmente los contenedores no se actualizan automáticamente en los servidores. Es necesario conectarse mediante ssh y modificar los docker-compose.yml para que referencien a las versiones deseadas.


## Pasos para la creación de nuevos entornos
En esta sección se describen el conjunto de pasos necesarios para dejar todos los servicios funcionado en una máquina virtual desde cero.

### Prerequisitos
Se debe contar con una VM accesible mediante SSH, que cuente con las siguientes dependencias instaladas:
* docker
* docker-compose
* Nginx
  
Es necesario conectarse mediante SSH a la VM, y ejecutar los siguientes pasos:
1. Clonar [avaldao-docker](https://github.com/ACDI-Argentina/avaldao-docker) en el directorio ``/srv/avaldao``.
2. Copiar la configuración necesaria para el contenedor de feathers en ``/etc/avaldao/feathers``. Esto comprende el archivo default.json y un archivo ``.env`` que contiene las credenciales de pinata y la URL de conexión a mongo atlas.
3. Iniciar los contenedores, para eso posicionarse en ``/srv/avaldao`` y ejecutar ``docker-compose up -f {filename} -d``. Esto iniciará los contenedores y expondra en los servicios en puertos que luego serán referenciados por nginx.
4. Copiar el build de la dapp en `/var/www/html/dapp`. Por cuestiones de permisos es recomendable crear un usuario *deployer* y copiar el build en ``/home/deployer/dapp`` y luego crear un link simbolico desde la ubicación antes mencionada
5. Copiar los archivos que se encuentran dentro del directorio *nginx*, los cuales contienen la configuración de los distintos subdominios a ``/etc/nginx/sites-available``. Editarlos en caso de que sea necesario, y luego crear links simbolicos desde ``/etc/nginx/sites-enabled`` para dejarlos disponibles. Es importante que el sitio raiz contenga una directiva root que referencie al directorio del paso 4. Por ejemplo: ``root /var/www/html/beta/dapp;``. Una vez actualizada la configuración ejecutar ``nginx -s reload`` para que tome los cambios.

Luego de este punto, tendremos todos los servicios ejecutandose, y accesibles desde los subdominios que hayamos creado.

