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
