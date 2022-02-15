# Diseño

## Modelo de datos

![Modelo de datos](images/modelo-de-datos.svg)

## Máquinas de estados

Máquina de estados de *Aval*.

![Máquina de estados de Aval](images/maquina-de-estados-de-aval.svg)

Máquina de estados de *Cuota*.

![Máquina de estados de Cuota](images/maquina-de-estados-de-cuota.svg)

Máquina de estados de *Reclamo*.

![Máquina de estados de Reclamo](images/maquina-de-estados-de-reclamo.svg)

## Smart contract

El diseño del smart contract de Avaldao se visualiza a continuación:

![Smart Contracts](images/smart-contract-design.svg)

- *Avaldao*: es una app de *Aragon* que centraliza operaciones sobre avales como su creación y firmado.
- *Aval*: representa un contrato de aval entre los usuarios de Avaldao. Aquí se bloquean los fondos de un aval.
- *Fondo de Garantía Vault*: almacena lo fondos crypto de garantías de Avaldao.
- *Exchange Rate Provider*: provee la cotización de los token utilizados en las garantías.

## Firma de aval

La firma del aval se realiza off chain primeramente, sin costos de RBTC, almacenando la firma de los usuarios en MongoDB. La firma es requerida a través del estandar [EIP-712](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-712.md), el cual especifica la firma de un mensaje estructurado.

El mensaje firmado por el usuario tiene el siguiente formato, con datos de ejemplo:

```
aval: 0x02f369569d33C6FeCBc9dcDF9C86F865C9255eEc
infoCid: /ipfs/QmPKLdLSMqqdAPKb5wNfMWWTeVVswoThhD1xdpjJaanqJB
avaldao: 0xee4b388fb98420811C9e04AE8378330C05A2735a
solicitante: 0x0bfA3B6b0E799F2eD34444582187B2cDf2fB11a7
comerciante: 0x36d1d3c43422EF3B1d7d23F20a25977c29BC3f0e
avalado: 0x9063541acBD959baeB6Bf64158944b7e5844534a
```

La wallet requiere la siguinte firma:

![eip-712-sign](images/eip-712-sign.png)

De esta manera, el usuario visualiza qué aval está firmando.

Una vez que todos los usuarios firman off chain el aval, se firma el aval on chain, verificando la firma de cada uno de los usuarios. Esta última operación sí tiene costo de RBTC ya que requiere de una transacción en la blockchain.

La secuencia de estas operaciones se visualiza a continuación:

![Secuencia de firma de conformidad de aval](images/secuencia-firma-conformidad-aval.svg)

## Desbloqueo automático de fondos

El desbloqueo automáticos de todos lo avales se realiza ejecutando el método `Avaldao.sol#unlockFunds()` con la cuenta de un usuario con rol de `Avaldao`.

Para ejecutar dicho método puede ejecutarse el siguiente comando dentro del proyecto:

- Desarrollo

```
npm run rsk-regtest:desbloquear-fondos
```

- Testing

```
npm run rsk-testnet:desbloquear-fondos
```

- Producción

```
npm run rsk-mainnet:desbloquear-fondos
```

Esta ejecución puede realizarse manualmente en cualquier momento, o hacerse periódicamente (por ejemplo, una vez al mes) a través de un cron como se explica en el siguiente apartado.

### Configuración de cron

Para configurar el cron en un sistema operativo Linux deben realizarse las siguientes acciones:

1. Hacer un clone del proyecto en una ruta deseada, por ejemplo `/home/avaldao`.

```
$ cd /home/avaldao
$ git clone https://github.com/ACDI-Argentina/avaldao-contract.git
$ cd avaldao-contract
```

Según el ambiente donde se ejecuta el cron, debe configurarse el *branch* de trabajo.

- Desarrollo

```
git checkout master
```

- Testing

```
git checkout testing
```

- Producción

```
git checkout production
```

Por último, instalar las dependencias.

```
$ npm install
```

2. Instalar y configurar `cron`.

```
# Before installing cron on an Ubuntu machine, update the computer’s local package index:
$ sudo apt update

# Then install cron with the following command:
$ sudo apt install cron

# You’ll need to make sure it’s set to run in the background too:
$ sudo systemctl enable cron
```

3. Editar los crones.

```
$ crontab -e
```

Y agregar el job de desbloqueo automático de fondos de aval según el ambiente, para ejecutarse en este caso el primer día de cada mes a las 00:00hs.

> Cron expressions  editor: https://crontab.guru

- Desarrollo

```
# Avaldao: Desbloqueo automático de fondos.
0 0 1 * * cd /home/avaldao/avaldao-contract && npm run rsk-regtest:desbloquear-fondos >> /home/avaldao_desbloqueo_automatico.log
```

- Testing

```
# Avaldao: Desbloqueo automático de fondos.
0 0 1 * * cd /home/avaldao/avaldao-contract && npm run rsk-testnet:desbloquear-fondos >> /home/avaldao_desbloqueo_automatico.log
```

- Producción

```
# Avaldao: Desbloqueo automático de fondos.
0 0 1 * * cd /home/avaldao/avaldao-contract && npm run rsk-mainnet:desbloquear-fondos >> /home/avaldao_desbloqueo_automatico.log
```

La salida del script es enviada al archivo `/home/avaldao_desbloqueo_automatico.log`.