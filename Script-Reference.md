## Script Reference: Overview

The Polkadot SDK for Unity includes several key scripts and components, each with a specific purpose to enhance your development experience:

- **NetworkManager**: Manages connections to blockchain nodes and wallet integration, ensuring stable network communication.
- **StorageManager**: Responsible for polling blockchain storage, providing a consistent and updated view of on-chain data.
- **ScreenState**: A utility for managing UI state transitions, useful for handling different screens or UI elements in response to user interactions or data changes.
- **CachingManager**: Handles file operations, particularly for wallet-related functionalities within the Substrate .NET Wallet library.
- **Singleton**: A generic implementation of the singleton pattern for MonoBehaviours, ensuring a single instance of a class.
- **UnityMainThreadDispatcher**: Facilitates thread-safe execution of tasks on Unity's main thread, essential for updating UI elements in response to external callbacks.

These guidelines are based on the Polkadot SDK for Unity team's approach, with openness to optimizations and suggestions.

## Architectural Principles

When creating applications with the Polkadot SDK for Unity, it's beneficial to follow these general architectural principles:

- **Segregation of Concerns**: Modularize your project, ensuring each script or module has a specific purpose. This leads to a clearer structure, making your project easier to understand and maintain.
- **Keep it Simple and Stupid (KISS)**: Strive for simplicity in your design choices. Simpler solutions are often more efficient and easier to manage.

Adhering to these principles greatly enhances project organization and effectiveness, particularly when working with complex technologies like the Polkadot SDK for Unity.