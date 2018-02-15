FaucetBot is a Testnet Lightning Faucet that will open a payment channel upon request. The payment channel can be opened with an initial balance. 

## FaucetBot Commands
 * [OPENFAUCET](#openfaucet)
 * [GETBALANCE](#getbalance)
 * [GETINFO](LightningBuddy-Commands#getinfo)

<img src="https://raw.githubusercontent.com/elaineo/LightningBuddy/master/docs/faucet.png" width=600>

### GETBALANCE

Request FaucetBot's wallet balance. 

#### Parameters

None.

#### Returns

* `WalletBalance` - Balance of FaucetBot's lightning node wallet
* `ChannelBalance` - Sum of channels balances denominated in satoshis

#### Example

<img src="https://raw.githubusercontent.com/elaineo/LightningBuddy/master/docs/getbalance.png" width=600>