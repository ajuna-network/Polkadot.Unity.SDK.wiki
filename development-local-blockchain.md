## For who is it?

The full development environment targets devs and teams, that want to test the functionalities of a substrate-based chain in a local environment. It also allows us to have a very close runtime and unity frontend development workflow.

## What skills are needed?

A basic understanding of substrate and pallets will help a lot in moving fast forward. It's not an essential requirement, but it will make your life easier. For this purpose, it is suggested to read the [Substrate Tutorials](https://docs.substrate.io/tutorials/).

## Step by Step Guide

### Setup a local blockchain environment
If you want to start working with Unity on a blockchain the minimum requirement is that you can access a blockchain. The following possibilities exist.

- Target a hosted Blockchain, through a (secure) web socket
- Target a local Blockchain, through a HTTP-connection

If you target a hosted blockchain you can skip this part and jump to the [generate the extension](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/wiki/development-local-blockchain#generate-the-extension) part.

To set up a local blockchain, you can either run a docker container, as an example you can follow the [hexalem docker guide](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/wiki/Demo-Game-Docker) or you can set up your substrate blockchain environment, which is advised for runtime engineers, and devs that want to leverage the full potential of the SDK.

To set up a local substrate blockchain environment ready to hack, follow this tutorial [build a local blockchain](https://docs.substrate.io/tutorials/build-a-blockchain/build-local-blockchain/).

In the next step, you will create the individual SDK to access your local blockchain.

### Generate the Extension

To create your Extension library, which builds upon the Substrate .NET API, you will need to have your local blockchain up and running, you can follow either the [Toolchain readme](https://github.com/SubstrateGaming/Substrate.NET.Toolchain), read the [generate extension page](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/wiki/Generate-Extension), or follow the few steps here.

```sh
dotnet new install Substrate.DotNet.Template
```
Create a directory called Substrate.MyNode.NET (`mkdir Substrate.MyNode.NET`) then change into this directory (c`d Substrate.MyNode.NET`) and execute the commands. (Make sure to change to the version of the template you previously installed)

```sh
dotnet new sln
dotnet new substrate \
   --sdk_version 0.4.8 \
   --rest_service Substrate.MyNode.NET.RestService \
   --net_api Substrate.MyNode.NET.NetApiExt \
   --rest_client Substrate.MyNode.NET.RestClient \
   --metadata_websocket ws://127.0.0.1:9944 \
   --generate_openapi_documentation false \
   --force \
   --allow-scripts yes
```

This should look similar to this ...

![astarNET](https://user-images.githubusercontent.com/17710198/228181453-b0cb6e15-8681-4cbe-b330-b265ecf00847.gif)


[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/t4u99ttPous/0.jpg)](http://www.youtube.com/watch?v=t4u99ttPous)

