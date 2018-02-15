
 * [GETINFO](#getinfo)
 * [CONNECT](#connect)
 * [GETINVOICE](#getinvoice)
 * [PAY](#pay)
 * [FUNDCHANNEL](#fundchannel)

### GETINFO

Request information about the lightning node attached to a bot. This command is usually issued between bots to exchange contact information.

#### Parameters

None.

#### Returns

* `URI` - Lightning node URI, in the form of `node_id`@`host` (which can end in `:port` if not default)

#### Example

<img src="https://raw.githubusercontent.com/elaineo/twitning/master/docs/getinfo.png" width="600">

### CONNECT

Connect to another lightning node. This command is issued as an instruction from the bot owner to the bot.

#### Parameters
One of the following:
* `username` - Twitter user that you wish to connect to
* `URI` - Target node, in the form of `node_id`@`host` (which can end in `:port` if not default)

#### Returns

* `node_id` - Node ID of connected peer

#### Example

<img src="https://raw.githubusercontent.com/elaineo/twitning/master/docs/connect.png" width="600">

### GETINVOICE

Request an invoice for some amount. This command is usually issued between bots following a payment instruction.

#### Parameters
* `amount` - Amount to invoice, in satoshis
* `description` (optional) - Description of invoice

#### Returns

* `invoice` - [BOLT11](https://github.com/lightningnetwork/lightning-rfc/blob/master/11-payment-encoding.md) invoice for payer

#### Example

<img src="https://raw.githubusercontent.com/elaineo/twitning/master/docs/getinvoice.png" width="600">

### PAY

Pay a Twitter user. This command is issued as an instruction from the bot owner to the bot.

#### Parameters
* `amount` - Amount to send, in satoshis
* `username` - Twitter user that you wish to pay
* `description` (optional) - Description of payment

#### Returns

* `preimage` - payment preimage which hashes to the 'payment_hash' generated in the invoice, to prove that the payment was successful.

#### Example

<img src="https://raw.githubusercontent.com/elaineo/twitning/master/docs/pay.png" width="600">

### FUNDCHANNEL

Fund payment channel to a Twitter user's lightning node. This command is issued as an instruction from the bot owner to the bot.

#### Parameters
* `username` - Twitter user that you wish to fund a channel with
* `amount` (optional) - Number of satoshis to commit to the channel. Will default to amount set in `config.py`

#### Returns

* `funding_txid` - Transaction ID of funding transaction

#### Example

<img src="https://raw.githubusercontent.com/elaineo/twitning/master/docs/fundchannel.png" width="600">