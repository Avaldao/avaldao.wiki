# Releases

En esta sección de se listan las especificaciones de las versiones liberada. Las versiones son nonmbradas siguiendo la nomenclatura de [Semantic Versioning](https://semver.org/)

## v1.0.1

### Smart contracts Mainnet

```
PS C:\dev\acdi\project\avaldao-contract> $env:DAO_ADDRESS="0xd598F0116dd8c36b4E2aEcF7ac54553E93bD340A"
PS C:\dev\acdi\project\avaldao-contract> npm run rsk-mainnet:deploy

> @acdi/avaldao-contract@1.0.1 rsk-mainnet:deploy C:\dev\acdi\project\avaldao-contract
> buidler deploy --network rskMainnet

All contracts have already been compiled, skipping compilation.
Network: 30 rskMainnet.
Aragon DAO upgrade: 0xd598F0116dd8c36b4E2aEcF7ac54553E93bD340A.
 - DAO: 0xd598F0116dd8c36b4E2aEcF7ac54553E93bD340A
 - ACL: 0x1fE3a70Fec6B6eF8A289eACD964E6A45d6EbFEfD
Admin deploy
 - Admin Base: 0x41963b4175cCc34bfeA7f37a224968aB36F0f2a7
 - Admin: 0xf11F972F1b3f57F9B02CDeE317640CFC293D958E
Fondo de Garantía Vault deploy
 - Fondo de Garantía Vault Base: 0x472fa850ccade6F3f2673465568747918c3f17e3
 - Fondo de Garantía Vault: 0x6A638EcBea06ffFBe1876E814F9C124417c7d8ae
Avaldao deploy
 - Avaldao Base: 0xADbf18b508a75A7CdF9CB20C2338b85DDaFA0f63
 - Avaldao: 0x3d45BB04B6D825dc10f832F9Af7144022A5A5Aae
Set permissions
 - CREATE_PERMISSIONS_ROLE
 - SET_EXCHANGE_RATE_PROVIDER_ROLE
     - Deployer: 0x60Fcf72766F805c04B272796EF1B0B7c4D051c46
 - ENABLE_TOKEN_ROLE
     - Deployer: 0x60Fcf72766F805c04B272796EF1B0B7c4D051c46
 - TRANSFER_ROLE
     - Avaldao: 0x3d45BB04B6D825dc10f832F9Af7144022A5A5Aae
     - Account 1: 0x42378fEad5534DbAFf26E7Fc10d24Cb9C6648b1e
Admin initialized
- ERC20 Tokens
- RBTC Exchange Rate
 - MoCState: 0xb9C42EFc8ec54490a37cA91c423F7285Fa01e257
 - RoCState: 0x541F68a796Fe5ae3A381d2Aa5a50b975632e40A6
Exchange Rate Provider deploy.
Fondo de Garantía Vault initialized
 - ExchangeRateProvider: 0xf527425BAdbeA6E3838Cd8fCaE55FBb6974FdE13
Enable token funds
 - Enable RBTC
 - RifToken
 - DocToken
Avaldao initialized
PS C:\dev\acdi\project\avaldao-contract> 
```

### Smart contracts Testnet

```
> @acdi/avaldao-contract@1.0.1 rsk-testnet:deploy C:\dev\acdi\project\avaldao-contract
> buidler deploy --network rskTestnet

All contracts have already been compiled, skipping compilation.
Network: 31 rskTestnet.
Aragon DAO deploy.
 - DAO: 0x246afF04959fc235067260d14CB2FCa9F3499517
 - ACL: 0xAC10c68461Bb112E1483447fFB344977a0263c9E
Admin deploy
 - Admin Base: 0x360A3C146A5e53A818ca480e784B86A72b9199B9
 - Admin: 0x3C2Ee4e94ff0e9c2f3C34da59d87877223adcF57
Fondo de Garantía Vault deploy
 - Fondo de Garantía Vault Base: 0x28F9A3a723307A5AE8E4ce7491e886517124D620
 - Fondo de Garantía Vault: 0xBd84B4B0127053E5b89005C83cDCf7988Be6984F
Avaldao deploy
 - Avaldao Base: 0x49Ca54FB5ee95ec2689a8Dd767B043f4c9E4e055
 - Avaldao: 0x8B5A25dBAdfA0c252060ee0b052B59dAf1009F13
Set permissions
 - CREATE_PERMISSIONS_ROLE
 - SET_EXCHANGE_RATE_PROVIDER_ROLE
     - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
 - ENABLE_TOKEN_ROLE
     - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
 - TRANSFER_ROLE
     - Avaldao: 0x8B5A25dBAdfA0c252060ee0b052B59dAf1009F13
     - Account 1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
Admin initialized
- ERC20 Tokens
- RBTC Exchange Rate
 - MoCState: 0x0adb40132cB0ffcEf6ED81c26A1881e214100555
 - RoCState: 0x496eD67F77D044C8d9471fe86085Ccb5DC4d2f63
Exchange Rate Provider deploy.
Fondo de Garantía Vault initialized
 - ExchangeRateProvider: 0xf46Fa396A8267914ACa29Db1035d8587ff825A47
Enable token funds
 - Enable RBTC
 - RifToken
 - DocToken
Avaldao initialized
PS C:\dev\acdi\project\avaldao-contract> 
```

## v1.0.0-alpha.8

### Smart contracts

```
> @acdi/avaldao-contract@1.0.0-alpha.8 rsk-testnet:deploy C:\dev\acdi\project\avaldao-contract
> buidler deploy --network rskTestnet

All contracts have already been compiled, skipping compilation.
Network: 31 rskTestnet.
Aragon DAO deploy.
 - DAO: 0x13eE7574c074672f6D03FF3E46498C446FCa8492
 - ACL: 0x2Ef99c0D20552573D6A0C4719d58fAA58683918D
Admin deploy
 - Admin Base: 0x23A6727FbA0bE164c30E20c3870124b7A4a7B3B5
 - Admin: 0x82A91DD791a00F5C9b8AfC24D7B66e62a3B340c2
Avaldao deploy
 - Avaldao Base: 0xe759B1C00f7A7D861E48d2df50226050Ad6a238A
 - Avaldao: 0xF3DC026B103EeEB4df54806E325Ce1C16cBB5Ed0
Fondo de Garantía Vault deploy
 - Fondo de Garantía Vault Base: 0xacAfF6C2Ab7A421202D7103F382eD6Bf65035857
 - Fondo de Garantía Vault: 0x544769F1D5c707A504ea4EC017c8FBa751E52799
Set permissions
 - CREATE_PERMISSIONS_ROLE
 - SET_EXCHANGE_RATE_PROVIDER_ROLE
     - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
 - ENABLE_TOKEN_ROLE
     - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
 - TRANSFER_ROLE
     - Avaldao: 0xF3DC026B103EeEB4df54806E325Ce1C16cBB5Ed0
Admin initialized
Fondo de Garantía Vault initialized
Avaldao initialized
- ERC20 Tokens
- RBTC Exchange Rate
 - MoCState: 0x0adb40132cB0ffcEf6ED81c26A1881e214100555
 - RoCState: 0x496eD67F77D044C8d9471fe86085Ccb5DC4d2f63
Exchange Rate Provider deploy.
 - ExchangeRateProvider: 0xDCB040A7DBEA97c4e2D322b847239057F0AeF475
Enable token funds
 - Enable RBTC
 - RifToken
 - DocToken
```

## v1.0.0-alpha.7

### Smart contracts

```
PS C:\dev\acdi\project\avaldao-contract> npm run rsk-testnet:deploy

> @acdi/avaldao-contract@1.0.0-alpha.7 rsk-testnet:deploy C:\dev\acdi\project\avaldao-contract
> buidler deploy --network rskTestnet

All contracts have already been compiled, skipping compilation.
Network: 31 rskTestnet.
Aragon DAO deploy.
 - DAO: 0xd42A0a649419D09DA29536fa58Bcf59C370fAAb6
 - ACL: 0x81798dCCde0732A8291eE6d2a1884a5fd9D7450a
Avaldao deploy
 - Avaldao Base: 0xEAAD697486c3272C255e773715613E8E5B4B528C
 - Avaldao: 0x47cb5762C59483b699927f3e3Da2DaaB4aF274C8
 - Fondo de Garantía Vault Base: 0x6f225E6bbE72F3330e0D73B3ea305f63f5370EE5
 - Fondo de Garantía Vault: 0x503d473654605Fce127462097E54B3743096283A
 - Set permissions
   - CREATE_PERMISSIONS_ROLE
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - ENABLE_TOKEN_ROLE
   - TRANSFER_ROLE
       - Avaldao: 0x47cb5762C59483b699927f3e3Da2DaaB4aF274C8
 - Fondo de Garantía Vault initialized
 - Avaldao initialized
 - ERC20 Tokens
 - RBTC Exchange Rate
   - MoCState: 0x0adb40132cB0ffcEf6ED81c26A1881e214100555
   - RoCState: 0x496eD67F77D044C8d9471fe86085Ccb5DC4d2f63
Exchange Rate Provider deploy.
   - ExchangeRateProvider: 0x7178B3174Ba495cc6128dCaE95118F27F677dC0a
 - Enable token funds
   - Enable RBTC
   - RifToken
   - DocToken
```

## v1.0.0-alpha.6

### Smart contracts

```
_> npm run rsk-testnet:deploy

> @acdi/avaldao-contract@1.0.0-alpha.6 rsk-testnet:deploy C:\dev\acdi\project\avaldao-contract
> buidler deploy --network rskTestnet

All contracts have already been compiled, skipping compilation.
Network: 31 rskTestnet.
Aragon DAO deploy.
 - DAO: 0xe4F57d64A9b4f1B071AaC644EB1f337cBd21D37a
 - ACL: 0x45343Fe57023D62c7c4c452ba230F2b73c8A62fE
Avaldao deploy
 - Avaldao Base: 0xb8620CC79E3b774D644585F4E4dB3e0CdF47ac57
 - Avaldao: 0x65BA636FBFC797c09d74caD6395875eB7aBf8007
 - Fondo de Garantía Vault Base: 0x401d7d209702bCe9c30BA24550f9bFd0f7859EfB
 - Fondo de Garantía Vault: 0x6b564bE09b5D906e495ea6B5cf88897150205c5B
 - Set permissions
   - CREATE_PERMISSIONS_ROLE
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - ENABLE_TOKEN_ROLE
   - TRANSFER_ROLE
       - Avaldao: 0x65BA636FBFC797c09d74caD6395875eB7aBf8007
 - Fondo de Garantía Vault initialized
 - Avaldao initialized
 - ERC20 Tokens
 - RBTC Exchange Rate
   - MoCState: 0x0adb40132cB0ffcEf6ED81c26A1881e214100555
   - RoCState: 0x496eD67F77D044C8d9471fe86085Ccb5DC4d2f63
Exchange Rate Provider deploy.
   - ExchangeRateProvider: 0x4eBa7BD4cA8F1114ED13F518bB9Ba70cB4ba4B8D
 - Enable token funds
   - Enable RBTC
   - RifToken
   - DocToken
```

## v1.0.0-alpha.4

### Smart contracts

```
_> npm run rsk-testnet:deploy

> @acdi/avaldao-contract@1.0.0-alpha.5 rsk-testnet:deploy C:\dev\acdi\project\avaldao-contract
> buidler deploy --network rskTestnet

All contracts have already been compiled, skipping compilation.
Network: 31 rskTestnet.
Aragon DAO deploy.
 - DAO: 0x62881C4b83785d5d673b5c1f01E559497BA64559
 - ACL: 0x2D86a9F88da15de142A95fd4e7d37f8E73435Efc
Avaldao deploy
 - Avaldao Base: 0x22ad188Aa154e0508a393462519ddf342cAd1294
 - Avaldao: 0x2Dbe9597cb05C63629A9112F39930877A29f1957
 - Fondo de Garantía Vault Base: 0x41Bb7876314e52E510CB6Ce74bf336a16e342C31
 - Fondo de Garantía Vault: 0xE5312835257CB0fA631Cd9DA35BD40CB300e6665
 - Set groups
 - Set permissions
   - CREATE_AVAL_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - ENABLE_TOKEN_ROLE
   - TRANSFER_ROLE
       - Avaldao: 0x2Dbe9597cb05C63629A9112F39930877A29f1957
 - Fondo de Garantía Vault initialized
 - Avaldao initialized
 - ERC20 Tokens
 - RBTC Exchange Rate
   - MoCState: 0x0adb40132cB0ffcEf6ED81c26A1881e214100555
   - RoCState: 0x496eD67F77D044C8d9471fe86085Ccb5DC4d2f63
Exchange Rate Provider deploy.
   - ExchangeRateProvider: 0x9885379173Ca04fBb26281048b510E4057bfb1B5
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