# Checking Dependencies for Polkadot SDK for Unity

To use the Polkadot SDK for Unity effectively, ensure these dependencies are in place:

## Substrate .NET API  
  
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/2059c622-613a-483c-bfda-83fa80eae31d)
  
Core integration for Substrate blockchains, handling JSON-RPC, payload-signature integration, and translating Rust types into C# versions.
  
## Substrate .NET Extension  
  
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/6bdbcc36-3f0a-4467-bf40-28c2708e2649)
    
Generated from the Substrate .NET Toolchain, this library creates a complete C# SDK for specific blockchains. Essential is the Dynamic Link Library (DLL) `Substrate.xxx.NET.NetApiExt`.
  
## Substrate .NET Wallet (Optional)
  
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/0bf82959-1460-44dd-9948-ecdbd3737f0b)
  
Adds wallet creation functionalities, including encrypted JSON file export/import.
  
## Wrapper Libraries (Optional)
  
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/302acc25-b384-495f-97d3-d5fd9bbc2d20)

***

Simplify blockchain function access and integrate game logic. They combine fragmented blockchain data into single objects, easing development efforts.

These dependencies are critical for successful integration and operation of the Polkadot SDK within Unity projects.