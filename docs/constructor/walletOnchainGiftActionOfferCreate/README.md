[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / walletOnchainGiftActionOfferCreate

# walletOnchainGiftActionOfferCreate

```tl
walletOnchainGiftActionOfferCreate#e50fd20e flags:# offer_address:string counterparty_address:flags.0?string price:long amount:long service_fee:long expires_at:flags.1?int = WalletOnchainGiftAction;
```

* ID : `#e50fd20e`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/walletOnchainGiftActionOfferCreate/](https://tl.liveproto.dev/constructor/walletOnchainGiftActionOfferCreate/)
* Telegram docs : [core.telegram.org/constructor/walletOnchainGiftActionOfferCreate](https://core.telegram.org/constructor/walletOnchainGiftActionOfferCreate)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `offer_address` | `string` | Required |  |
| `counterparty_address` | `string` | Optional `flags.0` |  |
| `price` | `long` | Required |  |
| `amount` | `long` | Required |  |
| `service_fee` | `long` | Required |  |
| `expires_at` | `int` | Optional `flags.1` |  |

## Type

[`WalletOnchainGiftAction`](../../type/WalletOnchainGiftAction/README.md)

Other constructors of this type : [`walletOnchainGiftActionBuy`](../../constructor/walletOnchainGiftActionBuy/README.md) , [`walletOnchainGiftActionDelist`](../../constructor/walletOnchainGiftActionDelist/README.md) , [`walletOnchainGiftActionChangePrice`](../../constructor/walletOnchainGiftActionChangePrice/README.md) , [`walletOnchainGiftActionOfferAccept`](../../constructor/walletOnchainGiftActionOfferAccept/README.md) , [`walletOnchainGiftActionOfferCancel`](../../constructor/walletOnchainGiftActionOfferCancel/README.md) , [`walletOnchainGiftActionOfferDecline`](../../constructor/walletOnchainGiftActionOfferDecline/README.md) , [`walletOnchainGiftActionOfferExpire`](../../constructor/walletOnchainGiftActionOfferExpire/README.md)

## Related

[`walletOnchainGiftActionOfferAccept`](../../constructor/walletOnchainGiftActionOfferAccept/README.md) , [`walletOnchainGiftActionOfferCancel`](../../constructor/walletOnchainGiftActionOfferCancel/README.md) , [`walletOnchainGiftActionOfferDecline`](../../constructor/walletOnchainGiftActionOfferDecline/README.md) , [`walletOnchainGiftActionOfferExpire`](../../constructor/walletOnchainGiftActionOfferExpire/README.md) , [`walletOnchainGiftActionBuy`](../../constructor/walletOnchainGiftActionBuy/README.md) , [`walletOnchainGiftActionDelist`](../../constructor/walletOnchainGiftActionDelist/README.md) , [`messageActionStarGiftOnchainOffer`](../../constructor/messageActionStarGiftOnchainOffer/README.md) , [`walletOnchainGiftActionChangePrice`](../../constructor/walletOnchainGiftActionChangePrice/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
