# Releases

En esta sección de se listan las especificaciones de las versiones liberada. Las versiones son nonmbradas siguiendo la nomenclatura de [Semantic Versioning](https://semver.org/)

## v1.0.1

### Smart contracts Mainnet

```
PS C:\dev\acdi\project\avaldao-contract> $env:DAO_CONTRACT_ADDRESS="0x4FDaCd7A2E7734298fFf59eA11Df0Cb2B0bf3b70"                     
PS C:\dev\acdi\project\avaldao-contract> $env:ADMIN_CONTRACT_ADDRESS="0x7D64C1532Efa7bd0d1554b4876d01e8c273fA129"                   
PS C:\dev\acdi\project\avaldao-contract> $env:EXCHANGE_RATE_PROVIDER_CONTRACT_ADDRESS="0x6ccE02997A1D66a088DC7fdB59E808C40986fD2E"  
PS C:\dev\acdi\project\avaldao-contract> $env:BUIDLER_NETWORK="rskMainnet"
PS C:\dev\acdi\project\avaldao-contract> npm run rsk-mainnet:deploy                                                                 

> @acdi/avaldao-contract@1.0.1 rsk-mainnet:deploy C:\dev\acdi\project\avaldao-contract
> npm run compile && buidler deploy --network rskMainnet


> @acdi/avaldao-contract@1.0.1 compile C:\dev\acdi\project\avaldao-contract
> copy-files-from-to && buidler compile --force

Reading copy instructions from file copy-files-from-to.cjson

Starting copy operation in "default" mode: (overwrite option is on)
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Admin.json to artifacts/Admin.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ExchangeRateProvider.json to artifacts/ExchangeRateProvider.json      
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/MoCStateMock.json to artifacts/MoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoCStateMock.json to artifacts/RoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/DocTokenMock.json to artifacts/DocTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RifTokenMock.json to artifacts/RifTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACL.json to artifacts/ACL.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACLHelpers.json to artifacts/ACLHelpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACLSyntaxSugar.json to artifacts/ACLSyntaxSugar.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Admin.json to artifacts/Admin.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/AppStorage.json to artifacts/AppStorage.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/AragonApp.json to artifacts/AragonApp.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Autopetrified.json to artifacts/Autopetrified.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ConversionHelpers.json to artifacts/ConversionHelpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/DocTokenMock.json to artifacts/DocTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EfemConstants.json to artifacts/EfemConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ERC20.json to artifacts/ERC20.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EtherTokenConstant.json to artifacts/EtherTokenConstant.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EVMScriptRegistryConstants.json to artifacts/EVMScriptRegistryConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EVMScriptRunner.json to artifacts/EVMScriptRunner.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ExchangeRateProvider.json to artifacts/ExchangeRateProvider.json      
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IACL.json to artifacts/IACL.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IACLOracle.json to artifacts/IACLOracle.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IEVMScriptExecutor.json to artifacts/IEVMScriptExecutor.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IEVMScriptRegistry.json to artifacts/IEVMScriptRegistry.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IKernel.json to artifacts/IKernel.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IKernelEvents.json to artifacts/IKernelEvents.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IMoCState.json to artifacts/IMoCState.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Initializable.json to artifacts/Initializable.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IRoCState.json to artifacts/IRoCState.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IsContract.json to artifacts/IsContract.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IVaultRecoverable.json to artifacts/IVaultRecoverable.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/KernelAppIds.json to artifacts/KernelAppIds.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/KernelNamespaceConstants.json to artifacts/KernelNamespaceConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/MoCStateMock.json to artifacts/MoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Petrifiable.json to artifacts/Petrifiable.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ReentrancyGuard.json to artifacts/ReentrancyGuard.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RifTokenMock.json to artifacts/RifTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoCStateMock.json to artifacts/RoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoleConstants.json to artifacts/RoleConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/SafeERC20.json to artifacts/SafeERC20.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/SafeMath.json to artifacts/SafeMath.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/TimeHelpers.json to artifacts/TimeHelpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Uint256Helpers.json to artifacts/Uint256Helpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/UnstructuredStorage.json to artifacts/UnstructuredStorage.json        
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/VaultRecoverable.json to artifacts/VaultRecoverable.json
Compiling...


contracts/FondoGarantiaVault.sol:2:1: Warning: Experimental features are turned on. Do not use experimental features on live deployments.
pragma experimental ABIEncoderV2;
^-------------------------------^



contracts/Avaldao.sol:2:1: Warning: Experimental features are turned on. Do not use experimental features on live deployments.      
pragma experimental ABIEncoderV2;
^-------------------------------^



contracts/Aval.sol:357:13: Warning: This declaration shadows an existing declaration.
            uint256 montoFiat,
            ^---------------^
contracts/Aval.sol:70:5: The shadowed declaration is here:
    uint256 public montoFiat; // Monto en moneda FIAT requerido para el aval, medido en centavos de USD.
    ^----------------------^




contracts/Aval.sol:360:13: Warning: This declaration shadows an existing declaration.
            CuotaStatus status
            ^----------------^
contracts/Aval.sol:74:5: The shadowed declaration is here:
    Status public status; // Estado del aval.
    ^------------------^




@aragon/os/contracts/acl/IACL.sol:13:5: Warning: Functions in interfaces should be declared external.
    function hasPermission(address who, address where, bytes32 what, bytes how) public view returns (bool);
    ^-----------------------------------------------------------------------------------------------------^



@aragon/os/contracts/evmscript/IEVMScriptRegistry.sol:24:5: Warning: Functions in interfaces should be declared external.
    function getScriptExecutor(bytes script) public view returns (IEVMScriptExecutor);
    ^--------------------------------------------------------------------------------^



@aragon/os/contracts/common/VaultRecoverable.sol:49:34: Warning: Unused function parameter. Remove or comment out the variable name 
to silence this warning.
    function allowRecoverability(address token) public view returns (bool) {
                                 ^-----------^

Compiled 38 contracts successfully
All contracts have already been compiled, skipping compilation.
2022-11-16T23:07:03.303Z
Network: 30 rskMainnet.

Aragon DAO
-------------------------------------
 - DAO: 0x4FDaCd7A2E7734298fFf59eA11Df0Cb2B0bf3b70
 - ACL: 0x5a974DDb7A67275Aa7362872a7f2c9Ba702e329C

Admin Contract
-------------------------------------
 - Admin: 0x7D64C1532Efa7bd0d1554b4876d01e8c273fA129

Exchange Rate Provider Contract
-------------------------------------
 - Exchange Rate Provider: 0x6ccE02997A1D66a088DC7fdB59E808C40986fD2E

Fondo de Garantía Contract
-------------------------------------
 Deploy Fondo de Garantía
 - Fondo de Garantía Vault Base: 0xc8814E70b1586B28731558d56926B9a87DB69f44
 - Fondo de Garantía Vault: 0x7EBCA6DD2EFF325FfE68B2710F0f537ebc6D1Be9

Avaldao Contract
-------------------------------------
 Deploy Avaldao
 - Avaldao Base: 0x0bf9bB974BecbD6223fCdF37A5dDfBaf95c2803A
 - Avaldao: 0x6DC9BCDD6fe5822D7E52Ac06E3ae740faa5d57a5

Permisos
-------------------------------------
 - SET_EXCHANGE_RATE_PROVIDER_ROLE
   - User: 0x60Fcf72766F805c04B272796EF1B0B7c4D051c46
 - ENABLE_TOKEN_ROLE
   - User: 0x60Fcf72766F805c04B272796EF1B0B7c4D051c46
 - TRANSFER_ROLE
   - Contract: 0x6DC9BCDD6fe5822D7E52Ac06E3ae740faa5d57a5
   - User: 0x42378fEad5534DbAFf26E7Fc10d24Cb9C6648b1e

Inicialización
-------------------------------------
 - Fondo de Garantía Vault initialized
 - Avaldao initialized
PS C:\dev\acdi\project\avaldao-contract>
```

## v2.0.0

### Smart contracts Testnet

```
PS C:\dev\acdi\project\avaldao-contract> npm run rsk-testnet:deploy

> @acdi/avaldao-contract@2.0.0 rsk-testnet:deploy C:\dev\acdi\project\avaldao-contract
> npm run compile && buidler deploy --network rskTestnet


> @acdi/avaldao-contract@2.0.0 compile C:\dev\acdi\project\avaldao-contract
> copy-files-from-to && buidler compile --force

Reading copy instructions from file copy-files-from-to.cjson

Starting copy operation in "default" mode: (overwrite option is on)
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Admin.json to artifacts/Admin.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ExchangeRateProvider.json to artifacts/ExchangeRateProvider.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/MoCStateMock.json to artifacts/MoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoCStateMock.json to artifacts/RoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/DocTokenMock.json to artifacts/DocTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RifTokenMock.json to artifacts/RifTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACL.json to artifacts/ACL.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACLHelpers.json to artifacts/ACLHelpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACLSyntaxSugar.json to artifacts/ACLSyntaxSugar.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Admin.json to artifacts/Admin.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/AppStorage.json to artifacts/AppStorage.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/AragonApp.json to artifacts/AragonApp.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Autopetrified.json to artifacts/Autopetrified.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ConversionHelpers.json to artifacts/ConversionHelpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/DocTokenMock.json to artifacts/DocTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EfemConstants.json to artifacts/EfemConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ERC20.json to artifacts/ERC20.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EtherTokenConstant.json to artifacts/EtherTokenConstant.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EVMScriptRegistryConstants.json to artifacts/EVMScriptRegistryConstants.json  
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EVMScriptRunner.json to artifacts/EVMScriptRunner.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ExchangeRateProvider.json to artifacts/ExchangeRateProvider.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IACL.json to artifacts/IACL.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IACLOracle.json to artifacts/IACLOracle.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IEVMScriptExecutor.json to artifacts/IEVMScriptExecutor.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IEVMScriptRegistry.json to artifacts/IEVMScriptRegistry.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IKernel.json to artifacts/IKernel.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IKernelEvents.json to artifacts/IKernelEvents.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IMoCState.json to artifacts/IMoCState.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Initializable.json to artifacts/Initializable.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IRoCState.json to artifacts/IRoCState.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IsContract.json to artifacts/IsContract.json
on                                                                                                          verable.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/KernelNamespaceConstants.json to artifacts/KeronnelNamespaceConstants.json                                                                                  nelNamespaceConstants.json      
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/MoCStateMock.json to artifacts/MoCStateMock.jsonon
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Petrifiable.json to artifacts/Petrifiable.jsonard.json
                                                                                                            on
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ReentrancyGuard.json to artifacts/ReentrancyGuonard.json                                                                                                    json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RifTokenMock.json to artifacts/RifTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoCStateMock.json to artifacts/RoCStateMock.json                                                                                                          s.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoleConstants.json to artifacts/RoleConstants.uredStorage.jsonjson                                                                                                        rable.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/SafeERC20.json to artifacts/SafeERC20.json    
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/SafeMath.json to artifacts/SafeMath.json      
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/TimeHelpers.json to artifacts/TimeHelpers.json

 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Uint256Helpers.json to artifacts/Uint256Helpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/UnstructuredStorage.json to artifacts/UnstructuredStorage.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/VaultRecoverable.json to artifacts/VaultRecoverable.json
Compiling...


contracts/FondoGarantiaVault.sol:2:1: Warning: Experimental features are turned on. Do not use experimental 
features on live deployments.
pragma experimental ABIEncoderV2;
^-------------------------------^



contracts/Avaldao.sol:2:1: Warning: Experimental features are turned on. Do not use experimental features on live deployments.
pragma experimental ABIEncoderV2;
^-------------------------------^



contracts/Aval.sol:357:13: Warning: This declaration shadows an existing declaration.
            uint256 montoFiat,
            ^---------------^
contracts/Aval.sol:70:5: The shadowed declaration is here:
    uint256 public montoFiat; // Monto en moneda FIAT requerido para el aval, medido en centavos de USD.    
    ^----------------------^




contracts/Aval.sol:360:13: Warning: This declaration shadows an existing declaration.
            CuotaStatus status
            ^----------------^
contracts/Aval.sol:74:5: The shadowed declaration is here:
    Status public status; // Estado del aval.
    ^------------------^




@aragon/os/contracts/acl/IACL.sol:13:5: Warning: Functions in interfaces should be declared external.
    function hasPermission(address who, address where, bytes32 what, bytes how) public view returns (bool);
    ^-----------------------------------------------------------------------------------------------------^



@aragon/os/contracts/evmscript/IEVMScriptRegistry.sol:24:5: Warning: Functions in interfaces should be declared external.
    function getScriptExecutor(bytes script) public view returns (IEVMScriptExecutor);
    ^--------------------------------------------------------------------------------^



@aragon/os/contracts/common/VaultRecoverable.sol:49:34: Warning: Unused function parameter. Remove or comment out the variable name to silence this warning.
    function allowRecoverability(address token) public view returns (bool) {
                                 ^-----------^

Compiled 38 contracts successfully
All contracts have already been compiled, skipping compilation.
2022-08-11T14:56:07.107Z
Network: 31 rskTestnet.

Aragon DAO
-------------------------------------
 Deploy Aragon DAO.
 - DAO: 0x0ECaDc44331509A486123E538A9B54447D109d70
 - ACL: 0x8299EC1F9705ED97846769CA81F0dE45eac689eC

Admin Contract
-------------------------------------
 Deploy Admin
 - Admin Base: 0xE0490Cb1B5C56d70B7F6549b310D407B05A2E15E
 - Admin: 0x35e08235457394A1C50dF3C1641BD4996F2EBB5F
 Permisos
 - CREATE_PERMISSIONS_ROLE
   - User: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
 - Admin initialized

Exchange Rate Provider Contract
-------------------------------------
 - Rif Token: 0x19f64674d8a5b4e652319f5e239efd3bc969a1fe
 - Doc Token: 0xCB46c0ddc60D18eFEB0E586C17Af6ea36452Dae0
 - MoC State: 0x0adb40132cB0ffcEf6ED81c26A1881e214100555
 - RoC State: 0x496eD67F77D044C8d9471fe86085Ccb5DC4d2f63
 Deploy Exchange Rate Provider.
 - Exchange Rate Provider: 0x0BdfeC3D2EC961a9398DCA6BF77E0027e964Fc24

Fondo de Garantía Contract
-------------------------------------
 Deploy Fondo de Garantía
 - Fondo de Garantía Vault Base: 0x9CDc589dF17A639a71cdA27aE68D49F249e75eCD
 - Fondo de Garantía Vault: 0x95Caa33B65e07474F627AaF5D3E23b846489A0D1

Avaldao Contract
-------------------------------------
 Deploy Avaldao
 - Avaldao Base: 0xc95fc438cBc6437016EDCea465c6eC91048E5A59
 - Avaldao: 0x0185e73DaaC1FBF56f71448477026A6A3Dd39aFE

Permisos
-------------------------------------
 - SET_EXCHANGE_RATE_PROVIDER_ROLE
   - User: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
 - ENABLE_TOKEN_ROLE
   - User: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
 - TRANSFER_ROLE
   - Contract: 0x0185e73DaaC1FBF56f71448477026A6A3Dd39aFE
   - User: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB

Inicialización
-------------------------------------
 - Fondo de Garantía Vault initialized
 - Avaldao initialized
PS C:\dev\acdi\project\avaldao-contract>
```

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