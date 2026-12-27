[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / walletOnchainGiftActionOfferDecline

# walletOnchainGiftActionOfferDecline

```tl
walletOnchainGiftActionOfferDecline#c5a854ec flags:# offer_address:string counterparty_address:flags.0?string price:flags.1?long refund_amount:long = WalletOnchainGiftAction;
```

* ID : `#c5a854ec`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/walletOnchainGiftActionOfferDecline/](https://tl.liveproto.dev/constructor/walletOnchainGiftActionOfferDecline/)
* Telegram docs : [core.telegram.org/constructor/walletOnchainGiftActionOfferDecline](https://core.telegram.org/constructor/walletOnchainGiftActionOfferDecline)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `offer_address` | `string` | Required |  |
| `counterparty_address` | `string` | Optional `flags.0` |  |
| `price` | `long` | Optional `flags.1` |  |
| `refund_amount` | `long` | Required |  |

## Type

[`WalletOnchainGiftAction`](../../type/WalletOnchainGiftAction/README.md)

Other constructors of this type : [`walletOnchainGiftActionBuy`](../../constructor/walletOnchainGiftActionBuy/README.md) , [`walletOnchainGiftActionDelist`](../../constructor/walletOnchainGiftActionDelist/README.md) , [`walletOnchainGiftActionChangePrice`](../../constructor/walletOnchainGiftActionChangePrice/README.md) , [`walletOnchainGiftActionOfferCreate`](../../constructor/walletOnchainGiftActionOfferCreate/README.md) , [`walletOnchainGiftActionOfferAccept`](../../constructor/walletOnchainGiftActionOfferAccept/README.md) , [`walletOnchainGiftActionOfferCancel`](../../constructor/walletOnchainGiftActionOfferCancel/README.md) , [`walletOnchainGiftActionOfferExpire`](../../constructor/walletOnchainGiftActionOfferExpire/README.md)

## Related

[`walletOnchainGiftActionOfferAccept`](../../constructor/walletOnchainGiftActionOfferAccept/README.md) , [`walletOnchainGiftActionOfferCancel`](../../constructor/walletOnchainGiftActionOfferCancel/README.md) , [`walletOnchainGiftActionOfferCreate`](../../constructor/walletOnchainGiftActionOfferCreate/README.md) , [`walletOnchainGiftActionOfferExpire`](../../constructor/walletOnchainGiftActionOfferExpire/README.md) , [`walletOnchainGiftActionBuy`](../../constructor/walletOnchainGiftActionBuy/README.md) , [`walletOnchainGiftActionDelist`](../../constructor/walletOnchainGiftActionDelist/README.md) , [`messageActionStarGiftOnchainOffer`](../../constructor/messageActionStarGiftOnchainOffer/README.md) , [`walletOnchainGiftActionChangePrice`](../../constructor/walletOnchainGiftActionChangePrice/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
