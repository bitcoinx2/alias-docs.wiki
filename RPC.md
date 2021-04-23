# RPC documentation

* `<arg>` means that an argument is required
* `[arg]` means that an argument is optional

How to accept private Alias transactions:

* Generate a new Alias address using `getnewprivateaddress`
* Call `listtransactions` in regular intervals. Filter for transactions where `address` is the new generated address. Store the `txid` and `amount`.
* Call `gettransaction <txid>`. Check whether `confirmations` meets your minimum requirement.

How to send private Alias transactions:

* Use `sendprivate` 

## Privacy-related RPC calls

This section lists the non-standard RPC calls that are related to Alias' privacy features.

Alias uses a dual-coin system, so there are "public" and "private" Alias coins. The system is implemented using stealth addresses and ring signatures. Private coins are split into fixed denominations. When being spent, they are mixed with 9 other unspent outputs of the network that have the same denomination, i.e. the ring size is always 10.

### `estimateprivatefee <amount> <ring_size> [narration]`

Estimate fees of a private transaction.

* `amount`: a positive rational number, rounded to the nearest 0.000001
* `ring_size`: a number of outputs of the same amount to include in the signature. Should be exactly 10.
* `narration` (optional): Short (max. 24 characters) text to be sent along with the (hypothetical) transaction.

Output:

* `Estimated bytes`: Estimated size of the transaction, in bytes.
* `Estimated inputs`: Estimated number of inputs used
* `Estimated outputs`: Estimated number of outputs generated
* `Estimated fee`: Estimated fee for the transaction.

### `getnewprivateaddress [label]`

Returns a new Alias private address for receiving payments anonymously.

* `label` (optional): a string that describes the purpose of the address (stored locally)
* if wallet is encrypted, requires wallet to be unlocked using `walletpassphrase`, first.

Output: A stealth address

### `importprivateaddress <scan_secret> <spend_secret> [label]`

Imports a stealth address.

* `scan_secret`: Stealth address secret that is required to see received payments.
* `spend_secret`: Stealth address secret that is required to send payments.
* `label` (optional): a string that describes the purpose of the address (stored locally)
* if wallet is encrypted, requires wallet to be unlocked using `walletpassphrase`, first.

Output: Success or error message

### `listprivateaddresses [show_secrets]`

List owned stealth addresses.

* `show_secrets` (optional): If 1, show scan and send secrets. If wallet is encrypted, requires wallet to be unlocked using `walletpassphrase`, first.

Output: JSON list containing:

* `Account`: Account that the following entries belong to
* `Stealth Address`:
  * If show_secrets == 0 (default): String of the form `<Stealth address> - <label>`
  * If show_secrets == 1:
    * `Label`: Address label
    * `Address`: Stealth address
    * `Scan Secret`: Stealth address secret that is required to see received payments.
    * `Spend Secret`: Stealth address secret that is required to send payments.

### `privateinfo [recalculate]`

List private outputs that exist on the Alias blockchain.

* `recalculate` (optional): If 1, recount private outputs.

Output: A JSON list containing: Table header, table entries (key-value pairs), summary entries

* JSON table columns:
  * `No.Exists`: Total number of outputs with this value
  * `No.Mature`: Number of mature outputs with this value
  * `No.Unspends`: Number of unspent outputs with this value
  * `No.Mixins`
  * `No.MixinsStaking`
  * `No.Stakes`
  * `No.Compromised`
  * `Compromised Height`
  * `Least Depth`
  * `value`: Output size
* `total outputs`: Total number of private outputs
* `total value`: Total value of private outputs ever created
* `total mature outputs`
* `total mature value`
* `total spend outputs`
* `total spend value`
* `total stake outputs`
* `total stake value`
* `total compromised outputs`
* `total compromised value`

### `privateoutputs [systemTotals] [show_immature_outputs]`

List private outputs that belong to this wallet.

* `systemTotals` (optional): If 1, show the total number of private outputs with the same size that exist on the Alias blockchain
* `show_immature_outputs` (optional): If 1, include immature private outputs.

Output: A JSON list containing: Table header, table entries (key-value pairs), summary entry

* JSON table columns:
  * If systemTotals == 0 (default): 
    * `No. of coins`: Number of outputs of this size
    * `amount`: Output size
  * If systemTotals == 1:
    * `No. of coins owned`: Number of outputs of this size
    * `No. of system coins available`: Total number of outputs of this size on the blockchain
    * `amount`: Output size
* `total` / `total currency owned`: Total value of private coins owned by this wallet

### `sendprivate <private_address> <amount> <ring_size> [narration] [comment] [comment-to]`

Make a private transaction.

* `private_address`: Recipient stealth address
* `amount`: a positive rational number, rounded to the nearest 0.000001
* `ring_size`: number of outputs of the same amount to include in the signature. Must be exactly 10.
* `narration` (optional): Short (max. 24 characters) text to be sent along with the transaction. Only readable by the recipient.
* `comment` (optional): Transaction comment for local record keeping
* `comment-to` (optional): Recipient description for local record keeping
* if wallet is encrypted, requires wallet to be unlocked using `walletpassphrase`, first.

Output: Transaction hash

### `sendprivatetopublic <private_address> <amount> <ring_size> [narration] [comment] [comment-to]`

Convert private Alias to public Alias. Can only be used within the same wallet, not for sending coins.

* `private_address`: Stealth address that belongs to the same account/wallet.
* `amount`: a positive rational number, rounded to the nearest 0.000001
* `ring_size`: number of outputs of the same amount to include in the signature. Must be exactly 10.
* `narration` (optional): Short (max. 24 characters) text to be sent along with the transaction. Only readable by the recipient.
* `comment` (optional): Transaction comment for local record keeping
* `comment-to` (optional): Recipient description for local record keeping
* if wallet is encrypted, requires wallet to be unlocked using `walletpassphrase`, first.

Output: Transaction hash

### `sendpublictoprivate <private_address> <amount> [narration] [comment] [comment-to]`

Convert public Alias to private Alias. Can only be used within the same wallet, not for sending coins.

* `private_address`: Stealth address that belongs to the same account/wallet.
* `amount`: a positive rational number, rounded to the nearest 0.000001
* `ring_size`: number of outputs of the same amount to include in the signature. Must be exactly 10.
* `narration` (optional): Short (max. 24 characters) text to be sent along with the transaction. Only readable by the recipient.
* `comment` (optional): Transaction comment for local record keeping
* `comment-to` (optional): Recipient description for local record keeping
* if wallet is encrypted, requires wallet to be unlocked using `walletpassphrase`, first.

Output: Transaction hash

## Standard RPC calls

This section lists RPC calls which are (mostly) in common with other cryptocurrencies. Currently incomplete. Please use the `help` RPC call to get a full list of available commands.

### `sendtoaddress <public_address> <amount> [comment] [comment-to] [narration]`

Make a public transaction.

* `public_address`: Recipient address
* `amount`: a positive rational number, rounded to the nearest 0.000001
* `comment` (optional): Transaction comment for local record keeping
* `comment-to` (optional): Recipient description for local record keeping
* `narration` (optional): Short (max. 24 characters) text to be included in the transaction. Readable by everyone.

Output: Transaction hash

### `listtransactions [account] [count] [from] [show_coinstake]`

Returns up to [count] most recent transactions skipping the first [from] transactions for account [account].

* `account` (optional): Broken, use `*`
* `count` (optional): Number of transactions to show. Default 10
* `from` (optional): Number of transactions to skip (e.g. skip the 10 most recent transactions). Default 0.
* `show_coinstake` (optional): If 0, hide staking transactions. Default 1.

Output: JSON list containing:

* `account`: Broken, please ignore. Sometimes the address label.
* `address`: The address the transaction was received to
* `category`: mature/immature. Whether the transaction can be spent or has to mature, first
* `amount`: Transaction amount
* `currency`: PUBLIC/PRIVATE. Indicates whether `address` is a public or private address
* `version`: Always 1.
* `confirmations`: The number of confirmations of this transaction (included block depth)
* `generated`: true/false. Whether this is a staking transaction or not
* `blockhash`: Hash of the block this transaction is included in
* `blockindex`: Position of this transaction in the block
* `blocktime`: Timestamp of the block
* `txid`: Transaction ID of this transaction
* `time`: Timestamp of the transaction
* `timereceived`: Timestamp of the time the transaction was received before it was included in a block
### `walletpassphrase <passphrase> <timeout> [stakingonly]`

Stores the wallet decryption key in memory for `timeout` seconds.

* `passphrase`: Clear text passphrase that unlocks the wallet
* `timeout`: Duration (in seconds) for which to unlock the wallet
* `stakingonly` (optional): If 1, sending functions are disabled.

Output: None