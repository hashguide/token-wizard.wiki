Sets finalizeAgent contract and crowdsale contract addresses as mint agents of token contract

1. Open MetaMask Chrome plugin

2. Connect to the network, where the crowdsale contract is deployed. For example, `mainnet`.

3. Choose an account, which is the owner of crowdsale. This account should has sufficient balance in this network too.

4. Send transaction to the address of the **token contract** with the data = `0x43214675` + `address_of_the_crowdsale_contract` + `0000000000000000000000000000000000000000000000000000000000000001`.

where `address_of_the_crowdsale_contract` - address of the crowdsale contract, normalized to 32 bytes (required number of zeros before address). 

For example, if you need to set crowdsale address `0x11bd7d75c081ae7deb9244981a72ceeb340bcbc1` as mint agent for token, the data should be: `0x4321467500000000000000000000000011bd7d75c081ae7deb9244981a72ceeb340bcbc10000000000000000000000000000000000000000000000000000000000000001`. Amount to send should be 0.

5. Send transaction to the address of the **token contract** with the data = `0x43214675` + `address_of_the_finalize_agent_contract` + `0000000000000000000000000000000000000000000000000000000000000001`.

where `address_of_the_finalize_agent_contract` - address of the finalize agent contract, normalized to 32 bytes (required number of zeros before address). 

For example, if you need to set finalize agent address `0x1be7505450bcd62b2001db8eefb9be1706db45c6` as mint agent for token, the data should be: `0x432146750000000000000000000000001be7505450bcd62b2001db8eefb9be1706db45c60000000000000000000000000000000000000000000000000000000000000001`. Amount to send should be 0.