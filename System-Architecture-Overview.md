## Introduction

Welcome to the system architecture overview for the Substrate xyz .NET implementation. This framework is crafted to facilitate robust interactions with Substrate blockchain nodes through .NET technologies. In this documentation, we will delineate the core components, elaborate on their functionalities, and illustrate their interplay within the ecosystem.

Building upon the Substrate .NET API, the Polkadot SDK for Unity offers enhanced capabilities including Wallet integration and Toolchain-generated artifacts, streamlining comprehensive blockchain access. Developers are presented with multiple pathways for integration, highlighting the importance of a foundational understanding of each component's utility and the advantages they bring to the table. This understanding is crucial for a seamless and effective integration process.

## Architecture Diagram

![Architecture](https://github.com/SubstrateGaming/Polkadot.Unity.SDK/assets/17710198/7a739d9c-95d4-4e46-aa04-7c4fb5c9c5fb)

## Components Description

### Substrate .NET API
Github: [Link](https://github.com/SubstrateGaming/Substrate.NET.API)
The Substrate .NET API serves as the foundational framework for interfacing with Substrate blockchain nodes. It facilitates essential blockchain-specific integrations and conversions, such as JSON RPC access, SCALE-encoding, and type conversions from Rust to C#. Additionally, it includes cryptographic algorithms necessary for payload signatures and other blockchain operations, thereby streamlining node communication.

Key functionalities of the Substrate .NET API include:

- **SubstrateClient**: A client communicates with RPC nodes, allowing users to query blockchain data, submit extrinsic, and listen to network events.
- **Substrate Types**: It supports all necessary Substrate/Rust types, ensuring accurate data representation and operations, including SCALE encoding and decoding.

### Substrate .NET Extension
