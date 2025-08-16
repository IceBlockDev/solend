# Solend Public

Solend Public is a monorepo of public repositories for the [Solend Protocol](https://solend.fi/). It contains a collection of tools and applications to interact with and build upon the Solend ecosystem.

This repository includes the following projects:

-   **`solend-sdk`**: A TypeScript SDK for interacting with the Solend program.
-   **`solend-lite`**: A lightweight, open-source client for the Solend protocol.
-   **`liquidator`**: A bot for liquidating over-exposed obligations on Solend.

## Projects

### `solend-sdk`

The Solend TypeScript SDK provides a convenient way to interact with the Solend protocol programmatically. It is the foundation for many Solend-related applications, including `solend-lite`.

**Key Features:**

*   Read on-chain data for lending markets and reserves.
*   Perform lending actions such as depositing, borrowing, withdrawing, and repaying.
*   Manage user rewards.
*   Create and send transactions for Solend actions.

For more detailed information, code examples, and API documentation, please refer to the [`solend-sdk` README](./solend-sdk/README.md).

### `solend-lite`

Solend Lite is a lightweight, open-source client for the Solend protocol. It is designed to be a backup interface for Solend and a starting point for developers who want to build their own custom applications on top of Solend.

**Key Features:**

*   Provides a simple and intuitive interface for interacting with the Solend protocol.
*   Can be easily forked and customized.
*   Serves as a practical example of how to use the `solend-sdk`.

To get started with Solend Lite, please see the instructions in the [`solend-lite` README](./solend-lite/README.md).

### `liquidator`

The Solend Liquidator is a bot that identifies and liquidates over-exposed loan positions (obligations) on the Solend protocol. Liquidators are rewarded with a bonus for helping to maintain the health of the protocol. This repository provides a starting point for the Solend community to build and run their own liquidator bots.

**Key Features:**

*   Identifies and liquidates underwater obligations.
*   Can be configured to automatically rebalance its wallet.
*   Can be targeted to specific markets.
*   Includes options for throttling to avoid rate-limiting issues.

For detailed setup and configuration instructions, please consult the [`liquidator` README](./liquidator/README.md).

## Development

This monorepo uses Yarn workspaces to manage the dependencies of the different projects. To get started with development, you will need to have Yarn installed. Please refer to the individual project READMEs for specific development instructions.

## Support

If you have any questions or need help with any of the projects in this repository, please join the [Solend Discord server](https://discord.gg/aGXvPNGXDT) and ask in the `#dev-support` channel.
