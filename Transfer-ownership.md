Paper explains how to transfer ownership of token contract to the address that holds collected ether, which filled at step 2 of Token Wizard.

## Transfer ownership from MyEtherWallet

1. Go to [https://www.myetherwallet.com/#contracts](https://www.myetherwallet.com/#contracts)

2. Choose the network. For example, `(ETH) Etherscan.io`, if your contract is in `mainnet`.

![](https://github.com/poanetwork/token-wizard/blob/master/docs/MyEtherWalletChooseNetwork.png)

3. Attach to your **token contract**: token contract address and its ABI are taken from the file downloaded at step 4 of Token Wizard. 
    * ABI of the contract is below the line `****Token contract ABI:****`

    Then click **Access** button.

![](https://github.com/poanetwork/token-wizard/blob/master/docs/MyEtherWalletAttachToContract.png)

4. In **Select a function** combo choose `transferOwnership` method

![](https://github.com/poanetwork/token-wizard/blob/master/docs/MyEtherWalletSelectFunction.png)

5. In **How would you like to access your wallet?** choose any preferable option. If you chose `MetaMask/Mist`, click "Connect to Metamask". 

![](https://github.com/poanetwork/token-wizard/blob/master/docs/MyEtherWalletConnectToMetaMask.png)

6. Fill **newOwner** input with the address that holds collected ether, which filled at step 2 of Token Wizard.

7. Click **Write**.

8. Choose 0 in **Amount to Send**. The **Gas Limit** will be calculated automatically. Click "Generate transaction".

![](https://github.com/poanetwork/token-wizard/blob/master/docs/MyEtherWalletGenerateTransactionBasic.png)

9. You'll see the transaction data. Click **Yes, I am sure. Make transaction.**.

![](https://github.com/poanetwork/token-wizard/blob/master/docs/MyEtherWalletGenerateTransactionExtended.png)

10. Confirm transaction in MetaMask popup.

## Transfer ownership by method signature

1. Open MetaMask Chrome plugin

2. Connect to the network, where the crowdsale contract is deployed. For example, `mainnet`.

3. Choose an account, which is the owner of crowdsale. This account should has sufficient balance in this network too.

4. Send transaction to the address of the **token contract** with the data = `0xf2fde38b` + `address_of_the_eth_holder_wallet`, where 
    * `0xf2fde38b` - the method's signature
    * `address_of_the_eth_holder_wallet` - address of the wallet which holds ethers filled at step 3 of Token Wizard setup, normalized to 32 bytes (required number of zeros before address). 

    For example, if you need to set wallet address `0x7ae09e9963c835959b06240ba69b00febdff681a`, the data should be: `0xf2fde38b0000000000000000000000007ae09e9963c835959b06240ba69b00febdff681a`. Amount to send should be 0.