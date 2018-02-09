To make distributed from Token Wizard tokens movable, you should finalize your crowdsale, when the crowdsale is ended. To do this you need to send 1 transaction to the last tier of your crowdsale. If you have only one tier, you need to send a transaction to it.

You can finalize crowdsale only once. Next call to `finalize()` will cause an error. See [example](https://kovan.etherscan.io/tx/0xc8a5c2e7bbf6a6b25c4c8b0655e5a25fe4d47324937362c26f5c66ce4b) of the error. 

*Note:* If you setup reserved tokens you should [distribute them first](https://github.com/poanetwork/token-wizard/wiki/Distribute-reserved-tokens) before finalizing crowdsale.

## Finalize from the Manage crowdsale page

1. Go to the manage crowdsale page for your crowdsales (see instructions [here](https://github.com/poanetwork/token-wizard/wiki/Manage-crowdsale-page))

2. If the crowdsale is ended and has not been finalized yet, the Finalize button will be enabled. Click it.

3. Confirm the transaction.

## Finalize from MyEtherWallet

1. Go to [https://www.myetherwallet.com/#contracts](https://www.myetherwallet.com/#contracts)

2. Choose the network. For example, `(ETH) Etherscan.io`, if your contract is in `mainnet`.

![](https://github.com/poanetwork/token-wizard/blob/master/docs/MyEtherWalletChooseNetwork.png)

3. Attach to your **last tier contract**. The last tier contract address and its ABI are taken from the file downloaded at Step 4 of Token Wizard: 
    * The last tier contract address is at this line: **Crowdsale contract address for [last tier name]** in the file.
    * ABI of the **crowdsale** contract is under this line: **Crowdsale contract ABI:** in the file.

    Then click **Access** button.

![](https://github.com/poanetwork/token-wizard/blob/master/docs/MyEtherWalletAttachToContract.png)

4. In **Select a function** combo choose `finalize` method.

![](https://github.com/poanetwork/token-wizard/blob/master/docs/MyEtherWalletSelectFunction.png)

5. In **How would you like to access your wallet?** choose any preferable option. If you chose `MetaMask/Mist`, click "Connect to Metamask". 

![](https://github.com/poanetwork/token-wizard/blob/master/docs/MyEtherWalletConnectToMetaMask.png)

6. Click **Write**.

7. Choose 0 in **Amount to Send**. The **Gas Limit** will be calculated automatically. Click "Generate transaction".

![](https://github.com/poanetwork/token-wizard/blob/master/docs/MyEtherWalletGenerateTransactionBasic.png)

8. You'll see the transaction data. Click **Yes, I am sure. Make transaction.**.

![](https://github.com/poanetwork/token-wizard/blob/master/docs/MyEtherWalletGenerateTransactionExtended.png)

9. Confirm transaction in MetaMask popup.