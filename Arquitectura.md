# Arquitectura

Aquí se detallan las principales decisiones de arquitectura de la plataforma.

## Layers

![Arquitectura](images/arquitectura.svg)

Avaldao se constituye de 4 layers:

- Application Layer Dapp - React: dapp que permite al usuario final interactuar con la plataforma de manera on-line. Además, ésta se comunica con los smart contracts en blockchain de RSK.
- Application Layer REST - Feathers: comunica la Dapp con la base de datos (off-chain) para la gestión de usuarios.
- Data Layer Off-Chain - MongoDB: almacena los datos off-chain de la aplicación.
- Data Layer Off-Chain - IPFS: almacena los datos y archivos off-chain de la aplicación de manera desentralizada.
- Application / Data Layer On-Chain - RSK: blockchain [RSK](https://www.rsk.co) utilizada para almacenar datos y ejecutar smart contracts. El principal smart contract es *Avaldao* encargado de registrar y mantener los fondos de garantía.

> *Application Layer REST - Feathers* y *Data Layer Off-Chain - MongoDB* son compartidos con la plataforma [Crowdfunding](https://github.com/ACDI-Argentina/efem-crowdfunding-dapp/wiki/EFEM-Crowdfunding-architecture).