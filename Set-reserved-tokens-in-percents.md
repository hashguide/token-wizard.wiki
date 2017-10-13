1. Open MetaMask Chrome plugin

2. Connect to the network, where the crowdsale contract is deployed. For example, `mainnet`.

3. Choose an account, which is the owner of crowdsale. This account should has sufficient balance in this network too.

4. Send transaction to the address of the **token contract** with the data = `0xf30f8508` + `address_for_tokens_reservation` + `0000000000000000000000000000000000000000000000000000000000000000` + `hex(number_of_percents)`.

where `address_for_tokens_reservation` - address, for which tokens are reserved, normalized to 32 bytes (required number of zeros before address);

`hex(number_of_percents)` - hex from number of percents, normalized to 32 bytes (required number of zeros before address). For example, we want to set *10%*. Hex from 10 will be `a` and normalized to 32 bytes will be: `000000000000000000000000000000000000000000000000000000000000000a`.

For example, if you need to reserve 10% of total number of issued tokens for wallet address `0xf1ed4f673e15f92855ec62d04208b168831dfa`, the data should be: `0xf30f850800000000000000000000000000f1ed4f673e15f92855ec62d04208b168831dfa0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000a`. Amount to send should be 0.