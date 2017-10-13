1. Open MetaMask Chrome plugin

2. Connect to the network, where the crowdsale contract is deployed. For example, `mainnet`.

3. Choose an account, which is the owner of crowdsale. This account should has sufficient balance in this network too.

4. Send transaction to the address of the **crowdsale contract** with the data = `0x0cc91bb9` + `whitelisted_address` + `0000000000000000000000000000000000000000000000000000000000000001` + `hex(min_number_of_tokens*10^decimals)` + `hex(max_number_of_tokens*10^decimals)`.

where `whitelisted_address` - address, to be whitelisted, normalized to 32 bytes (required number of zeros before address);

`hex(min_number_of_tokens*10^decimals)` - min number of tokens to buy multiplied to 10^decimals, hexed, normalized to 32 bytes (required number of zeros before address). For example, we want to set *1* min token to buy, with token decimals are *18*. `min_number_of_tokens*10^decimals` = 1*10^18 = `1000000000000000000`. Hex from it will be `de0b6b3a7640000` and normalized to 32 bytes will be: `0000000000000000000000000000000000000000000000000de0b6b3a7640000`.

`hex(max_number_of_tokens*10^decimals)` - max number of tokens to buy multiplied to 10^decimals, hexed, normalized to 32 bytes (required number of zeros before address). For example, we want to set *10* max tokens to buy, with token decimals are *18*. `max_number_of_tokens*10^decimals` = 10*10^18 = `10000000000000000000`. Hex from it will be `8ac7230489e80000` and normalized to 32 bytes will be: `0000000000000000000000000000000000000000000000008ac7230489e80000`.

For example, if you need to add wallet address `0x5f760fda9f0f313e465cd48c5f791ed5810714` to white list with min cap *1* and max cap *10* tokens, the data should be: `0x0cc91bb9000000000000000000000000000d9fcc806b84d6fe05b086868df658a999d92d00000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000de0b6b3a76400000000000000000000000000000000000000000000000000008ac7230489e80000`. Amount to send should be 0.