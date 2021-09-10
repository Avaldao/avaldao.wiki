# Releases

En esta sección de se listan las especificaciones de las versiones liberada. Las versiones son nonmbradas siguiendo la nomenclatura de [Semantic Versioning](https://semver.org/)

## v1.0.0-alpha.1

### Smart contracts

```
_> $env:DAO_ADDRESS="0x4dBD7eCfd0f6b792b4336e46C696C9164f4f75b7"
_> $env:EXCHANGE_RATE_PROVIDER_ADDRESS="0xa7A3fb7702FaDE27c98FB6D6ABEEe5C0cdE882bF"
_> npm run rsk-testnet:deploy

> @acdi/avaldao-contract@1.0.0 rsk-testnet:deploy C:\dev\acdi\project\avaldao-contract
> buidler deploy --network rskTestnet

All contracts have already been compiled, skipping compilation.
Network: 31 rskTestnet.
Aragon DAO update: 0x4dBD7eCfd0f6b792b4336e46C696C9164f4f75b7.
 - DAO: 0x4dBD7eCfd0f6b792b4336e46C696C9164f4f75b7
 - ACL: 0x599e06F85C2b6bE08206F689a35F706def0Bd103
Avaldao deploy
 - Libraries
   - Aval Lib: 0x29cda50B9426caa17C89FC2242DdD965f2481acC
 - Avaldao Base: 0xDCeCFF822654901742dF5aeE8404c8b8B7Eb8414
 - Avaldao: 0x02360c873d13b41Fcbd5664BBd394E200A072bF7
 - Vault Base: 0x60d371fB93E5aECa533797E5795F67C05D882D00
 - Vault: 0x7757bBB1ae812Fc7a3696DeD7bcf77Fe45c5cBaa
 - Set groups
 - Set permissions
   - CREATE_AVAL_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
       - Avaldao: 0x02360c873d13b41Fcbd5664BBd394E200A072bF7
 - ERC20 Tokens
 - RBTC Exchange Rate
   - MoCState: 0x0adb40132cB0ffcEf6ED81c26A1881e214100555
   - RoCState: 0x496eD67F77D044C8d9471fe86085Ccb5DC4d2f63
   - ExchangeRateProvider: 0xa7A3fb7702FaDE27c98FB6D6ABEEe5C0cdE882bF.
 - Initialized
```