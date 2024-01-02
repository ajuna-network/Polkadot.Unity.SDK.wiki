For effective use of the Polkadot SDK for Unity, ensure these dependencies are set up, compatible with .NETStandard 2.0, 2.1, and NET6:

### Substrate .NET API
Core integration for Substrate blockchains. Handles JSON-RPC, payload-signature integration, and Rust type translation into C#. Check [GitHub](https://github.com/SubstrateGaming/Substrate.NET.API) and [NuGet](https://www.nuget.org/packages/Substrate.NET.API/).  
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/2059c622-613a-483c-bfda-83fa80eae31d)  
  
### Substrate .NET Extension
Generated from the Substrate .NET Toolchain, it creates a tailored C# SDK for specific blockchains. Essential DLL: `Substrate.xxx.NET.NetApiExt`. Visit [GitHub](https://github.com/SubstrateGaming/Substrate.Chains.NET).  
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/6bdbcc36-3f0a-4467-bf40-28c2708e2649)  
  
### Substrate .NET Wallet (Optional)
Adds wallet functionalities, including encrypted JSON file management. More details on [GitHub](https://github.com/SubstrateGaming/Substrate.NET.Wallet) and [NuGet](https://www.nuget.org/packages/Substrate.NET.Wallet/).  
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/0bf82959-1460-44dd-9948-ecdbd3737f0b)  
  
### Wrapper Libraries (Optional)
Simplifies blockchain access, integrating game logic and consolidating data into single objects.  
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/302acc25-b384-495f-97d3-d5fd9bbc2d20)  