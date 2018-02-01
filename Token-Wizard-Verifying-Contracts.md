
**Important!:**
All information required for verification of Token Wizard contracts are located in a zip file. You must download it on Step 4 of Token Wizard. There is **no** way to get it later and you'll need to repeat wizard for the new set of contracts to get the file.

### Video instruction

Video from Stephen how to verify smart contracts created by Token Wizard:

[![Video instruction](https://img.youtube.com/vi/IDFFptAi8-4/0.jpg)](https://www.youtube.com/watch?v=IDFFptAi8-4)

### ABI Bytecode not matching deployed contract
__Sorry! The Compiled ByteCode for 'ContractName' does NOT match the Contract Creation Code for 'ContractAddress'.__  
__Unable to Verify Contract Source Code.__

If this is happening to you while trying to verify your contracts, please follow the video below to use the bytecode stored on the blockchain.

[![ABI Bytecode not a match video](https://img.youtube.com/vi/f7Gz648ivhQ/0.jpg)](https://www.youtube.com/watch?v=f7Gz648ivhQ)

### Explanation

Below is an example of the .zip file contents downloaded in Step 4

![Token Wizard Contracts File Structure from Final Step](https://github.com/oraclesorg/ico-wizard/blob/master/docs/WizardFinalStepFileStructure.png "Token Wizard Contracts File Structure from Final Step")

### There are two files for each Contract in the ZIP file that has been submitted to the network you were connected to at the time.

+ File ending with .sol is the **"Solidity Contract Code"** file, select all contents and paste in corresponding field on Etherscan.
 
+  The .txt file contains the **"Contract Address"**, **"Contract Name"**, and the **"Constructor Arguments ABI-encoded"** needed to fill the rest of the fields while verifying. 

+  You also need the **:SafeMathLibExt** Library_1 Name: field filled in with the correct Contract Address from your zip file. The only contract that doesn't need the Library Name is "SafeMathLibExt" itself, the rest will need the Math operations this contract provides. 
**Make sure you have the colon in front of Library Name. e.g., :SafeMathLibExt**

 See below for screenshots of an example contract submission for each. 

***

**Please note that these contract names MAY be different if you have additional features added, such as whitelist enabled, reserved tokens or multiple tiers. Always verify with your own files.**

Default Contract Name: SafeMathLibExt
![Token Wizard Verifying Contracts; SafeMathLibExt](https://github.com/oraclesorg/ico-wizard/blob/master/docs/SafeMathLibExt-verify-contract.png "Token Wizard Verifying Contracts; SafeMathLibExt")

Default Contract Name: CrowdsaleTokenExt
![Token Wizard Verifying Contracts; CrowdsaleTokenExt](https://github.com/oraclesorg/ico-wizard/blob/master/docs/CrowdsaleTokenExt-verify-contract.png "Token Wizard Verifying Contracts; CrowdsaleTokenExt")

Default Contract Name: FlatPricingExt
![Token Wizard Verifying Contracts; FlatPricingExt](https://github.com/oraclesorg/ico-wizard/blob/master/docs/FlatPricingExt-verify-contract.png "Token Wizard Verifying Contracts; FlatPricingExt")

Default Contract Name: MintedTokenCappedCrowdsaleExt
![Token Wizard Verifying Contracts; MintedTokenCappedCrowdsaleExt](https://github.com/oraclesorg/ico-wizard/blob/master/docs/MintedTokenCappedCrowdsaleExt-verify-contract.png "Token Wizard Verifying Contracts; MintedTokenCappedCrowdsaleExt")

Default Contract Name: ReservedTokensFinalizeAgent
![Token Wizard Verifying Contracts; ReservedTokensFinalizeAgent](https://github.com/oraclesorg/ico-wizard/blob/master/docs/ReservedTokensFinalizeAgent-verify-contract.png "Token Wizard Verifying Contracts; ReservedTokensFinalizeAgent")

These contracts were made from the most basic crowdsale option available from Token Wizard. It has a single tier, no whitelist, no reserved tokens and non modifiable. 