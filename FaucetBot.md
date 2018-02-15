<img src="https://raw.githubusercontent.com/elaineo/LightningBuddy/master/docs/faucetbot.png" width=250>

[FaucetBot](https://twitter.com/FaucetBot0) is a Testnet Lightning Faucet that will open a payment channel upon request. The payment channel can be opened with an initial balance. 

## FaucetBot Commands
 * [OPENFAUCET](#openfaucet)
 * [GETBALANCE](#getbalance)
 * [GETINFO](LightningBuddy-Commands#getinfo)

### OPENFAUCET

Create a payment channel with FaucetBot.
 
#### Parameters

* `amount` (optional) - Number of satoshis to commit to the channel. Will default to maximum amount available if not specified.
* `balance` (optional) - Initial balance in satoshis. 

#### Returns

* `funding_txid` - Transaction ID of funding transaction

<img src="https://raw.githubusercontent.com/elaineo/LightningBuddy/master/docs/faucet.png" width=600>

### GETBALANCE

Request FaucetBot's wallet balance. 

#### Parameters

None.

#### Returns

* `wallet_balance` - Balance of FaucetBot's lightning node wallet
* `channel_balance` - Sum of channels balances denominated in satoshis

#### Example

<img src="https://raw.githubusercontent.com/elaineo/LightningBuddy/master/docs/getbalance.png" width=600>