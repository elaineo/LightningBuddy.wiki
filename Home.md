Twitter relay for Lightning JSON-RPC interface

## Twitning Commands
 * [CONNECT](#connect)
 * [GETINFO](#getinfo)
 * INVOICE
 * PAY
 * FUNDCHANNEL

### CONNECT

Connect to another lightning node.

#### Parameters
One of the following:
* `username` - Twitter username
* `URI` - Target node, in the form of `pubkey`@`host` (which can end in `:port` if not default)

#### Example

<img src="https://raw.githubusercontent.com/elaineo/twitning/master/docs/connect.png" width="600">