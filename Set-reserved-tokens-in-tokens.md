1. Open MetaMask Chrome plugin

2. Connect to the network, where the crowdsale contract is deployed. For example `mainnet`.

3. Choose an account, which is the owner of crowdsale. This account should has sufficient balance at this network too.

4. Send transaction to the address of the **token contract** with the data = `0xf30f8508` + `address_for_tokens_reservation` + `hex(number_of_tokens*10^decimals)` + `0000000000000000000000000000000000000000000000000000000000000000`.

where `address_for_tokens_reservation` - address, for which tokens are reserved, normalized to 32 bytes (required number of zeros before address);

`hex(number_of_tokens*10^decimals)` - number of tokens multiplied to 10^decimals, hexed, normalized to 32 bytes (required number of zeros before address). For example, we want to set *10* tokens, which decimals are **18**. `number_of_tokens*10^decimals` = 10*10^18 = `10000000000000000000`. Hex from it will be `8ac7230489e80000` and normalized to 32 bytes will be: `0000000000000000000000000000000000000000000000008ac7230489e80000`.

For example, if you need to reserve 10 tokens for wallet address `0x5f760fda9f0f313e465cd48c5f791ed5810714`, the data should be: `0xf30f8508000000000000000000000000005f760fda9f0f313e465cd48c5f791ed58107140000000000000000000000000000000000000000000000008ac7230489e800000000000000000000000000000000000000000000000000000000000000000000`. Amount to send should be 0.