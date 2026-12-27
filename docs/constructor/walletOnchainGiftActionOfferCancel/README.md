[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / walletOnchainGiftActionOfferCancel

# walletOnchainGiftActionOfferCancel

```tl
walletOnchainGiftActionOfferCancel#65c8b78d flags:# offer_address:string counterparty_address:flags.0?string price:flags.1?long refund_amount:long fine:flags.2?long = WalletOnchainGiftAction;
```

* ID : `#65c8b78d`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/walletOnchainGiftActionOfferCancel/](https://tl.liveproto.dev/constructor/walletOnchainGiftActionOfferCancel/)
* Telegram docs : [core.telegram.org/constructor/walletOnchainGiftActionOfferCancel](https://core.telegram.org/constructor/walletOnchainGiftActionOfferCancel)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `offer_address` | `string` | Required |  |
| `counterparty_address` | `string` | Optional `flags.0` |  |
| `price` | `long` | Optional `flags.1` |  |
| `refund_amount` | `long` | Required |  |
| `fine` | `long` | Optional `flags.2` |  |

## Type

[`WalletOnchainGiftAction`](../../type/WalletOnchainGiftAction/README.md)

Other constructors of this type : [`walletOnchainGiftActionBuy`](../../constructor/walletOnchainGiftActionBuy/README.md) , [`walletOnchainGiftActionDelist`](../../constructor/walletOnchainGiftActionDelist/README.md) , [`walletOnchainGiftActionChangePrice`](../../constructor/walletOnchainGiftActionChangePrice/README.md) , [`walletOnchainGiftActionOfferCreate`](../../constructor/walletOnchainGiftActionOfferCreate/README.md) , [`walletOnchainGiftActionOfferAccept`](../../constructor/walletOnchainGiftActionOfferAccept/README.md) , [`walletOnchainGiftActionOfferDecline`](../../constructor/walletOnchainGiftActionOfferDecline/README.md) , [`walletOnchainGiftActionOfferExpire`](../../constructor/walletOnchainGiftActionOfferExpire/README.md)

## Related

[`walletOnchainGiftActionOfferAccept`](../../constructor/walletOnchainGiftActionOfferAccept/README.md) , [`walletOnchainGiftActionOfferCreate`](../../constructor/walletOnchainGiftActionOfferCreate/README.md) , [`walletOnchainGiftActionOfferDecline`](../../constructor/walletOnchainGiftActionOfferDecline/README.md) , [`walletOnchainGiftActionOfferExpire`](../../constructor/walletOnchainGiftActionOfferExpire/README.md) , [`walletOnchainGiftActionBuy`](../../constructor/walletOnchainGiftActionBuy/README.md) , [`walletOnchainGiftActionDelist`](../../constructor/walletOnchainGiftActionDelist/README.md) , [`messageActionStarGiftOnchainOffer`](../../constructor/messageActionStarGiftOnchainOffer/README.md) , [`walletOnchainGiftActionChangePrice`](../../constructor/walletOnchainGiftActionChangePrice/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
