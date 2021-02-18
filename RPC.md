# RPC documentation

This document lists the non-standard RPC calls that are related to Alias' privacy features.

* `<arg>` means that an argument is required
* `[arg]` means that an argument is optional

### `estimateprivatefee <amount> <ring_size> [narration]`

* `<amount>` is a real number and is rounded to the nearest 0.000001
* `<ring_size>` is a number of outputs of the same amount to include in the signature

### `getnewprivateaddress [label]`

Returns a new Alias private address for receiving payments anonymously.

* if wallet is encrypted, requires wallet passphrase to be set with `walletpassphrase` first

### `importprivateaddress <scan_secret> <spend_secret> [label]`

Import an owned stealth addresses.

* if wallet is encrypted, requires wallet passphrase to be set with `walletpassphrase` first

### `listprivateaddresses [show_secrets=0]`

List owned stealth addresses.

### `privateinfo [recalculate]`

list outputs in system.

### `privateoutputs [systemTotals] [show_immature_outputs]`

* `[systemTotals]` if true displays the total no. of coins in the system.

### `sendprivate <private_address> <amount> <ring_size> [narration] [comment] [comment-to]`

* `<amount>` is a real number and is rounded to the nearest 0.000001
* `<ring_size>` is a number of outputs of the same amount to include in the signature
  * warning: using a `ring_size` other than 10 is not possible
* if wallet is encrypted, requires wallet passphrase to be set with `walletpassphrase` first

### `sendprivatetopublic <private_address> <amount> <ring_size> [narration] [comment] [comment-to]`

* `<amount>` is a real number and is rounded to the nearest 0.000001
* `<ring_size>` is a number of outputs of the same amount to include in the signature
  * warning: using a ring_size other than 10 is not possible
* if wallet is encrypted, requires wallet passphrase to be set with `walletpassphrase` first

### `sendpublictoprivate <private_address> <amount> [narration] [comment] [comment-to]`

* `<amount>` is a real number and is rounded to the nearest 0.000001
* if wallet is encrypted, requires wallet passphrase to be set with `walletpassphrase` first
