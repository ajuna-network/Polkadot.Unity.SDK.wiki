Generating the Extension project for your blockchain, is straightforward you can follow the guide under [Substrate .NET Toolchain](https://github.com/SubstrateGaming/Substrate.NET.Toolchain) or follow the step by step tutorial following.

### Installing the template
Install our .NET template with the following command:

```sh
dotnet new install Substrate.DotNet.Template
```

### Scaffolding a project

Using a terminal of your choice, create a new directory for your project and execute the following command in that directory:

create a new solution
```sh
dotnet new son
dotnet new substrate \
   --sdk_version x.y.z \
   --rest_service PROJECTNAME.RestService \
   --net_api PROJECTNAME.NetApiExt \
   --rest_client PROJECTNAME.RestClient \
   --metadata_websocket NODEURL \
   --generate_openapi_documentation false \
   --force \
   --allow-scripts yes
```
![image](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/c32074dd-cf5a-42ec-8d55-199eb11e4f64)


which generates a new solution and a couple of .NET projects in your project directory. 
(A description for all command parameters can be found [here](https://github.com/SubstrateGaming/Substrate.NET.Toolchain/blob/main/Tools/Substrate.DotNet.Template/README.md))
    

```txt
.
├─── .substrate
├─── .config
├─── PROJECTNAME.NetApiExt
├─── PROJECTNAME.RestClient
├─── PROJECTNAME.RestClient.Mockup
├─── PROJECTNAME.RestClient.Test
├─── PROJECTNAME.RestService
```