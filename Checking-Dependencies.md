For effective use of the Polkadot SDK for Unity, ensure these dependencies are set up, in the correct target framework .NETStandard 2.0, 2.1, or NET6.

## Substrate Gaming Libraries

### Substrate .NET API
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/2059c622-613a-483c-bfda-83fa80eae31d)  
Core integration for Substrate blockchains. Handles JSON-RPC, payload-signature integration, and Rust-type translation into C#. Check [GitHub](https://github.com/SubstrateGaming/Substrate.NET.API) and [NuGet](https://www.nuget.org/packages/Substrate.NET.API/).

Substrate .NET API needs additional core dependencies to work, please check the []() guide on how to generate and obtain them.
  
### Substrate .NET Extension
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/6bdbcc36-3f0a-4467-bf40-28c2708e2649)   
Generated from the Substrate .NET Toolchain, it creates a tailored C# SDK for specific blockchains. Essential DLL: `Substrate.xxx.NET.NetApiExt`. Visit [GitHub](https://github.com/SubstrateGaming/Substrate.Chains.NET).  
  
### Substrate .NET Wallet (Optional)
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/0bf82959-1460-44dd-9948-ecdbd3737f0b)  
Adds wallet functionalities, including encrypted JSON file management. More details on [GitHub](https://github.com/SubstrateGaming/Substrate.NET.Wallet) and [NuGet](https://www.nuget.org/packages/Substrate.NET.Wallet/).  
  
### Wrapper Libraries (Optional)
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/302acc25-b384-495f-97d3-d5fd9bbc2d20)   
Simplifies blockchain access, integrating game logic and consolidating data into single objects.  
  
## Core Dependencies

### How to get them

To add the core libraries of Substrate .NET API in the Debug or Release folder add the following part to your `.csproj` file.

```csharp
	<!--Set this to true if you want to generate all necessary/dependent DLLs in order to use them in Unity Project for example-->
	<PropertyGroup>
		<CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
	</PropertyGroup>
```

This will copy all dependencies to your local folder.

![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/dded3179-ed50-496e-95e1-6f249100835f)

From there you can simple drag & Drop them into your Plugins folder in Unity.

