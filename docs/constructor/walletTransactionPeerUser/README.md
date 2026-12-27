[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / walletTransactionPeerUser

# walletTransactionPeerUser

```tl
walletTransactionPeerUser#d4ea706d flags:# user_id:long address:string domain:flags.0?string = WalletTransactionPeer;
```

* ID : `#d4ea706d`
* Schema : API , Layer 238
* Added : [Layer 230](../../layer/230/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/walletTransactionPeerUser/](https://tl.liveproto.dev/constructor/walletTransactionPeerUser/)
* Telegram docs : [core.telegram.org/constructor/walletTransactionPeerUser](https://core.telegram.org/constructor/walletTransactionPeerUser)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `user_id` | `long` | Required |  |
| `address` | `string` | Required |  |
| `domain` | `string` | Optional `flags.0` |  |

## Type

[`WalletTransactionPeer`](../../type/WalletTransactionPeer/README.md)

Other constructors of this type : [`walletTransactionPeerAddress`](../../constructor/walletTransactionPeerAddress/README.md) , [`walletTransactionPeerOnramp`](../../constructor/walletTransactionPeerOnramp/README.md) , [`walletTransactionPeerUnsupported`](../../constructor/walletTransactionPeerUnsupported/README.md) , [`walletTransactionPeerChannel`](../../constructor/walletTransactionPeerChannel/README.md) , [`walletTransactionPeerTelegramGift`](../../constructor/walletTransactionPeerTelegramGift/README.md) , [`walletTransactionPeerOnchainGift`](../../constructor/walletTransactionPeerOnchainGift/README.md) , [`walletTransactionPeerStaking`](../../constructor/walletTransactionPeerStaking/README.md)

## Related

[`walletTransactionPeerAddress`](../../constructor/walletTransactionPeerAddress/README.md) , [`walletTransactionPeerChannel`](../../constructor/walletTransactionPeerChannel/README.md) , [`walletTransactionPeerOnramp`](../../constructor/walletTransactionPeerOnramp/README.md) , [`walletTransactionPeerStaking`](../../constructor/walletTransactionPeerStaking/README.md) , [`walletTransactionPeerUnsupported`](../../constructor/walletTransactionPeerUnsupported/README.md) , [`walletTransactionPeerOnchainGift`](../../constructor/walletTransactionPeerOnchainGift/README.md) , [`walletTransactionPeerTelegramGift`](../../constructor/walletTransactionPeerTelegramGift/README.md) , [`peerUser`](../../constructor/peerUser/README.md)

## Layer history

* [Layer 230](../../layer/230/README.md) : Added
