# RPC documentation

* `<arg>` means that an argument is required
* `[arg]` means that an argument is optional

## Privacy-related RPC calls

This section lists the non-standard RPC calls that are related to Alias' privacy features.

Alias uses a dual-coin system, so there are "public" and "private" Alias coins. The system is implemented using stealth addresses and ring signatures. Private coins are split into fixed denominations. When being spent, they are mixed with 9 other unspent outputs of the network that have the same denomination, i.e. the ring size is always 10.

### `estimateprivatefee <amount> <ring_size> [narration]`

Estimate fees of a private transaction.

* `amount`: a positive rational number, rounded to the nearest 0.000001
* `ring_size`: a number of outputs of the same amount to include in the signature. Should be exactly 10.
* `narration` (optional): Short (max. 24 characters) text to be sent along with the (hypothetical) transaction.

### `getnewprivateaddress [label]`

Returns a new Alias private address for receiving payments anonymously.

* `label` (optional): a string that describes the purpose of the address (stored locally)
* if wallet is encrypted, requires wallet to be unlocked using `walletpassphrase`, first.

### `importprivateaddress <scan_secret> <spend_secret> [label]`

Imports a stealth address.

* `scan_secret`: Stealth address secret that is required to see received payments.
* `spend_secret`: Stealth address secret that is required to send payments.
* `label` (optional): a string that describes the purpose of the address (stored locally)
* if wallet is encrypted, requires wallet to be unlocked using `walletpassphrase`, first.

### `listprivateaddresses [show_secrets]`

List owned stealth addresses.

* `show_secrets` (optional): If 1, show scan and send secrets. If wallet is encrypted, requires wallet to be unlocked using `walletpassphrase`, first.

### `privateinfo [recalculate]`

List private outputs that exist on the Alias blockchain.

* `recalculate` (optional): If 1, recount private outputs.

### `privateoutputs [systemTotals] [show_immature_outputs]`

List private outputs that belong to this wallet.

* `systemTotals` (optional): If 1, show the total number of private outputs with the same size that exist on the Alias blockchain
* `show_immature_outputs` (optional): If 1, include immature private outputs.

### `sendprivate <private_address> <amount> <ring_size> [narration] [comment] [comment-to]`

Make a private transaction.

* `private_address`: Recipient stealth address
* `amount`: a positive rational number, rounded to the nearest 0.000001
* `ring_size`: number of outputs of the same amount to include in the signature. Must be exactly 10.
* `narration` (optional): Short (max. 24 characters) text to be sent along with the transaction. Only readable by the recipient.
* `comment` (optional): Transaction comment for local record keeping
* `comment-to` (optional): Recipient description for local record keeping
* if wallet is encrypted, requires wallet to be unlocked using `walletpassphrase`, first.

### `sendprivatetopublic <private_address> <amount> <ring_size> [narration] [comment] [comment-to]`

Convert private Alias to public Alias. Can only be used within the same wallet, not for sending coins.

* `private_address`: Stealth address that belongs to the same account/wallet.
* `amount`: a positive rational number, rounded to the nearest 0.000001
* `ring_size`: number of outputs of the same amount to include in the signature. Must be exactly 10.
* `narration` (optional): Short (max. 24 characters) text to be sent along with the transaction. Only readable by the recipient.
* `comment` (optional): Transaction comment for local record keeping
* `comment-to` (optional): Recipient description for local record keeping
* if wallet is encrypted, requires wallet to be unlocked using `walletpassphrase`, first.

### `sendpublictoprivate <private_address> <amount> [narration] [comment] [comment-to]`

Convert public Alias to private Alias. Can only be used within the same wallet, not for sending coins.

* `private_address`: Stealth address that belongs to the same account/wallet.
* `amount`: a positive rational number, rounded to the nearest 0.000001
* `ring_size`: number of outputs of the same amount to include in the signature. Must be exactly 10.
* `narration` (optional): Short (max. 24 characters) text to be sent along with the transaction. Only readable by the recipient.
* `comment` (optional): Transaction comment for local record keeping
* `comment-to` (optional): Recipient description for local record keeping
* if wallet is encrypted, requires wallet to be unlocked using `walletpassphrase`, first.

## Standard RPC calls

This section lists RPC calls which are (mostly) in common with other cryptocurrencies. Currently incomplete. Please use the `help` RPC call to get a full list of available commands.

### `sendtoaddress <public_address> <amount> [comment] [comment-to] [narration]`

Make a public transaction.

* `public_address`: Recipient address
* `amount`: a positive rational number, rounded to the nearest 0.000001
* `comment` (optional): Transaction comment for local record keeping
* `comment-to` (optional): Recipient description for local record keeping
* `narration` (optional): Short (max. 24 characters) text to be included in the transaction. Readable by everyone.

### `walletpassphrase <passphrase> <timeout> [stakingonly]`

Stores the wallet decryption key in memory for `timeout` seconds.

* `passphrase`: Clear text passphrase that unlocks the wallet
* `timeout`: Duration (in seconds) for which to unlock the wallet
* `stakingonly` (optional): If 1, sending functions are disabled.