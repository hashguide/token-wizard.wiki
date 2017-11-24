ICO Wizard is a React application that connects to an Ethereum blockchain. To do this, it uses the injected `web3` object (available when using a browser like Mist, or when using the MetaMask extension). If the `web3` object is not injected and if the application is running in development node, it tries to connect directly to `localhost:8545`. This is useful during development to connect directly to a local node.

Besides React, MobX is used for state management and react-router for routing.

The code is under the `src` directory. Its most important sub-directories are `components` (for React components), `stores` (for MobX stores) and `utils` (for general purpose code).

Every step of the wizard has a corresponding component inside `src/components/step{One,Two,Three,Four}`. There are also components for the crowdsale and invest pages, with those same names.

There are several MobX stores that represent different parts of the global state of the application. Some of them are:

- **ContractStore**: stores the different contracts that were or will be deployed by the wizard
- **CrowdsalePageStore**: contains information about the created crowdsale (used in the crowdsale and invest pages)
- **TierStore**: stores the different tiers that make up the crowdsale
- **TokenStore**: stores information about the token that will be sold during the crowdsale
- **Web3Store**: contains the `web3` instance that will be used, and extra information like the current eth address of the user and the list of available accounts.