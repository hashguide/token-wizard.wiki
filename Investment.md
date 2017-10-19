## Invest from MyEtherWallet

3. Go to [https://www.myetherwallet.com/#contracts](https://www.myetherwallet.com/#contracts)

4. Choose the network. For example, `(ETH) Etherscan.io`, if your contract is in mainnet.

![](https://github.com/oraclesorg/ico-wizard/blob/master/docs/MyEtherWalletChooseNetwork.png)

5. Attach to your crowdsale contract: crowdsale contract address and ABI are from file downloaded at step 4. CLick **Access** button.

![](https://github.com/oraclesorg/ico-wizard/blob/master/docs/MyEtherWalletAttachToContract.png)

6. In **Select a function** combo choose `buy` method

![](https://github.com/oraclesorg/ico-wizard/blob/master/docs/MyEtherWalletSelectFunction.png)

7. In **How would you like to access your wallet?** choose any preferable option. If you chose `MetaMask/Mist`, click "Connect to Metamask". 

![](https://github.com/oraclesorg/ico-wizard/blob/master/docs/MyEtherWalletConnectToMetaMask.png)

8. Click **Write**.

9. Choose **Amount to Send** in eth in the appeared window. This is how much you will invest in eth. The **Gas Limit** will be calculated automatically. Click "Generate transaction".

![](https://github.com/oraclesorg/ico-wizard/blob/master/docs/MyEtherWalletGenerateTransaction.png)

10. You'll see the transaction data. Click **Yes, I am sure. Make transaction.**.

![](https://github.com/oraclesorg/ico-wizard/blob/master/docs/MyEtherWalletGenerateTransactionExtended.png)

11. Confirm transaction in MetaMask popup.

You can check the balance of tokens for user, who invested, in ICO wizard https://wizard.oracles.org/invest?addr=[crowdsale_address]&networkID=[network_id]. It should increase.

## Invest from MetaMask by method signature

1. Open MetaMask Chrome plugin

2. Connect to the network, where the crowdsale contract is deployed. For example, `mainnet`.

3. Choose an account with sufficient balance in this network.

4. Send transaction to the address of the **crowdsale contract** with the data `0xa6f2ae3a`. Value to send is in ETH. For example, if you put 0.01 to input, you will invest 0.01 ETH.

![](https://github.com/oraclesorg/ico-wizard/blob/master/docs/MetaMaskInvest.png)

