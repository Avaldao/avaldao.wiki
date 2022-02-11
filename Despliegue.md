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

## Producción (https://dapp.avaldao.com)
En el caso de producción, los subdominios disponibles son los siguientes:

* https://dapp.avaldao.com
* https://feathers.avaldao.com

El ambiente de producción tiene como dependencias los siguientes servicios:
* https://users.give4forest.org Servicio de usuarios compartido por give4forest y avaldao.
* https://ipfs.give4forest.org/ipfs/ Servicio de ipfs 

Para el caso del servicio de feathers, el mismo utiliza una base de datos mongo, implementada con el servicio [Mongo Atlas](https://www.mongodb.com/cloud/atlas). 

### Despliegue de nuevas versiones en producción 
Los repositorios de la dapp y feathers cuentan con actions que facilitan el despliegue de nuevas versiones para el ambiente productivo.  

En el caso de la dapp, los push sobre la rama **production** disparan un action que se encarga de generar el build de React con la configuración del ambiente productivo (envs/production.env) y copiarlo al directorio */var/www/avaldao/deploys/* en el servidor de producción.Además actualiza el link simbólico /var/www/html/dapp al último build que se haya realizado.
El resto de los builds quedan disponibles en el directorio de deploys por si es necesario ejecutar un rollback.

En el caso de feathers, los push sobre la rama **production** disparan un action que se encarga de generar la imagen *acdi/avaldao-feathers:production* y subirla a dockerhub.
Luego es necesario conectarse mediante ssh al servidor, ejecutar un docker pull y generar nuevamente los contenedores, ya que esta parte todavia no se encuentra automatizada.
## Pasos para la creación de nuevos entornos
En esta sección se describen el conjunto de pasos necesarios para dejar todos los servicios funcionado en una máquina virtual desde cero.

### Prerequisitos
VM con ubuntu 20 que cuente con las siguientes dependencias instaladas:
* docker
* docker-compose
* Nginx
* certbot (Necesario para dominios https)
 
Conectarse mediante SSH a la VM, y ejecutar los siguientes pasos:
1. Clonar [avaldao-docker](https://github.com/ACDI-Argentina/avaldao-docker) en el directorio ``/srv/avaldao``.
2. Copiar la configuración necesaria para el contenedor de feathers en ``/etc/avaldao/feathers``. Esto comprende el archivo default.json y un archivo ``.env`` que contiene las credenciales de pinata, la configuracion de JWT y la URL de conexión a mongo atlas. En este caso, las variables requeridas serán las siguientes: MONGO_DB,JWT_SECRET,JWT_AUDIENCE,JWT_ISSUER,PINATA_API_KEY,PINATA_SECRET_API_KEY
3. Iniciar los contenedores, posicionandose en ``/srv/avaldao`` y ejecutando ``docker-compose -f {filename} up -d``. Esto iniciará los contenedores y expondra en los servicios en puertos que luego serán referenciados por nginx.
4. Copiar el build de la dapp en `/var/www/html/dapp`. Por cuestiones de permisos es recomendable crear un usuario *deployer* y copiar el build en ``/home/deployer/dapp`` y luego crear un link simbolico desde la ubicación antes mencionada
5. Copiar los archivos que se encuentran dentro del directorio *nginx*/{env}, los cuales contienen la configuración de los distintos subdominios a ``/etc/nginx/sites-available``. Editarlos en caso de que sea necesario, y luego crear links simbolicos desde ``/etc/nginx/sites-enabled`` para dejarlos disponibles. Es importante que el sitio raiz contenga una directiva root que referencie al directorio del paso 4. Por ejemplo: ``root /var/www/html/beta/dapp;``. Una vez actualizada la configuración ejecutar ``nginx -s reload`` para que tome los cambios.
6. *(Opcional)* En el caso de querer exponer los servicios mediante https, ejecutar certbot para agregar los certificados.
   
Luego de este punto, tendremos todos los servicios ejecutandose, y accesibles desde los subdominios que hayamos creado.

