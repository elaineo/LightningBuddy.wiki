Twitter relay for Lightning JSON-RPC interface

## Twitning Commands
 * [GETINFO](#getinfo)
 * [CONNECT](#connect)
 * INVOICE
 * PAY
 * FUNDCHANNEL

### GETINFO

Request information about the lightning node attached to a bot.

#### Parameters

None.

#### Example



### CONNECT

Connect to another lightning node.

#### Parameters
One of the following:
* `username` - Twitter username
* `URI` - Target node, in the form of `pubkey`@`host` (which can end in `:port` if not default)

#### Example

<img src="https://raw.githubusercontent.com/elaineo/twitning/master/docs/connect.png" width="600">