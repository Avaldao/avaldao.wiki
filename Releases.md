# Releases

En esta sección de se listan las especificaciones de las versiones liberada. Las versiones son nonmbradas siguiendo la nomenclatura de [Semantic Versioning](https://semver.org/)

## v1.0.0-alpha.4

### Smart contracts

```
_> npm run rsk-testnet:deploy

> @acdi/avaldao-contract@1.0.0-alpha.4 rsk-testnet:deploy C:\dev\acdi\project\avaldao-contract
> buidler deploy --network rskTestnet

All contracts have already been compiled, skipping compilation.
Network: 31 rskTestnet.
Aragon DAO deploy.
 - DAO: 0xbED80BeA281542DFe67de5B30d08aE9615429910
 - ACL: 0x37a589E1544A1d7c11Ea3187b22f33cFE0D61858
Avaldao deploy
 - Avaldao Base: 0xA7C7CB27Cb3889AB1c2a1dc3F3024Fc392fe69Ec
 - Avaldao: 0x5bcC6117a22bFd85F5F3276499bEC615c17d7790
 - Fondo de Garantía Vault Base: 0x7F6D03e3e35975439912Fc0a67F3Fb7cc3B55a88
 - Fondo de Garantía Vault: 0x2F0D11eFb3aacd4ED56dcCfdEbe1FCaDFf06da9d
 - Set groups
 - Set permissions
   - CREATE_AVAL_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - ENABLE_TOKEN_ROLE
   - TRANSFER_ROLE
       - Avaldao: 0x5bcC6117a22bFd85F5F3276499bEC615c17d7790
 - Fondo de Garantía Vault initialized
 - Avaldao initialized
 - ERC20 Tokens
 - RBTC Exchange Rate
   - MoCState: 0x0adb40132cB0ffcEf6ED81c26A1881e214100555
   - RoCState: 0x496eD67F77D044C8d9471fe86085Ccb5DC4d2f63
Exchange Rate Provider deploy.
   - ExchangeRateProvider: 0x394009d8d67F7F0309F99B632587B1Fd4e0571Ed
 - Enable token funds
   - Enable RBTC
   - RifToken
   - DocToken
```

## v1.0.0-alpha.3

### Smart contracts

```
_> $env:EXCHANGE_RATE_PROVIDER_ADDRESS="0xa7A3fb7702FaDE27c98FB6D6ABEEe5C0cdE882bF"
_> npm run rsk-testnet:deploy
> @acdi/avaldao-contract@1.0.0-alpha.3 rsk-testnet:deploy C:\dev\acdi\project\avaldao-contract
> buidler deploy --network rskTestnet

All contracts have already been compiled, skipping compilation.
Network: 31 rskTestnet.
Aragon DAO deploy.
 - DAO: 0x177331a30286825d5D214Bb592F2d71D95440128
 - ACL: 0x426af1326A7f91fb98ccB90753d73a409e61256F
Avaldao deploy
 - Avaldao Base: 0xd88Ce12642c4724e7b6986Eb9E389E29E8121676
 - Avaldao: 0x282447f11CdA060075BccCA70010eed5481AE627
 - Fondo de Garantía Vault Base: 0x817D1878a9C233f2c281657947B7c1f025fA1Bbc
 - Fondo de Garantía Vault: 0xFdc593602548591e4cD9033d285CBB350e4E01d7
 - Set groups
 - Set permissions
   - CREATE_AVAL_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - ENABLE_TOKEN_ROLE
   - TRANSFER_ROLE
       - Avaldao: 0x282447f11CdA060075BccCA70010eed5481AE627
 - Fondo de Garantía Vault initialized
 - Avaldao initialized
 - ERC20 Tokens
 - RBTC Exchange Rate
   - MoCState: 0x0adb40132cB0ffcEf6ED81c26A1881e214100555
   - RoCState: 0x496eD67F77D044C8d9471fe86085Ccb5DC4d2f63
   - ExchangeRateProvider: 0xa7A3fb7702FaDE27c98FB6D6ABEEe5C0cdE882bF
 - Enable token funds
   - Enable RBTC
   - RifToken
   - DocToken
```

## v1.0.0-alpha.1

### Smart contracts

```
_> $env:EXCHANGE_RATE_PROVIDER_ADDRESS="0xa7A3fb7702FaDE27c98FB6D6ABEEe5C0cdE882bF"
_> npm run rsk-testnet:deploy

> @acdi/avaldao-contract@1.0.0-alpha.1 rsk-testnet:deploy C:\dev\acdi\project\avaldao-contract
> buidler deploy --network rskTestnet

Compiled 42 contracts successfully
Network: 31 rskTestnet.
Aragon DAO deploy.
 - DAO: 0xA48a78BF4Fdffd24104F39Cde2177723d91847C3
 - ACL: 0x66e2282D13E5F4026b272EF9b6ACe9540a1e875d
Avaldao deploy
 - Libraries
   - Aval Lib: 0xFB94F30dC7294C8ef75FFe056573186473442E5f
 - Avaldao Base: 0x378D23AAC3936A42cbC727A434E279676253B49c
 - Avaldao: 0x1E9b0F24A825e139E99BF54e4e02CFDFdaE017D2
 - Vault Base: 0xDc809c4c523C3AD112318139A515B7e40940c159
 - Vault: 0xaB6Ca68421f6609b8c129176f88188af67df2522
 - Set groups
 - Set permissions
   - CREATE_AVAL_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
       - Avaldao: 0x1E9b0F24A825e139E99BF54e4e02CFDFdaE017D2
 - ERC20 Tokens
 - RBTC Exchange Rate
   - MoCState: 0x0adb40132cB0ffcEf6ED81c26A1881e214100555
   - RoCState: 0x496eD67F77D044C8d9471fe86085Ccb5DC4d2f63
   - ExchangeRateProvider: 0xa7A3fb7702FaDE27c98FB6D6ABEEe5C0cdE882bF.
 - Initialized
```