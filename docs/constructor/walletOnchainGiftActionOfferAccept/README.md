[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / walletOnchainGiftActionOfferAccept

# walletOnchainGiftActionOfferAccept

```tl
walletOnchainGiftActionOfferAccept#f4d60e48 flags:# buyer:flags.0?true offer_address:string counterparty_address:string price:long service_fee:long = WalletOnchainGiftAction;
```

* ID : `#f4d60e48`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/walletOnchainGiftActionOfferAccept/](https://tl.liveproto.dev/constructor/walletOnchainGiftActionOfferAccept/)
* Telegram docs : [core.telegram.org/constructor/walletOnchainGiftActionOfferAccept](https://core.telegram.org/constructor/walletOnchainGiftActionOfferAccept)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `buyer` | `true` | Flag `flags.0` |  |
| `offer_address` | `string` | Required |  |
| `counterparty_address` | `string` | Required |  |
| `price` | `long` | Required |  |
| `service_fee` | `long` | Required |  |

## Type

[`WalletOnchainGiftAction`](../../type/WalletOnchainGiftAction/README.md)

Other constructors of this type : [`walletOnchainGiftActionBuy`](../../constructor/walletOnchainGiftActionBuy/README.md) , [`walletOnchainGiftActionDelist`](../../constructor/walletOnchainGiftActionDelist/README.md) , [`walletOnchainGiftActionChangePrice`](../../constructor/walletOnchainGiftActionChangePrice/README.md) , [`walletOnchainGiftActionOfferCreate`](../../constructor/walletOnchainGiftActionOfferCreate/README.md) , [`walletOnchainGiftActionOfferCancel`](../../constructor/walletOnchainGiftActionOfferCancel/README.md) , [`walletOnchainGiftActionOfferDecline`](../../constructor/walletOnchainGiftActionOfferDecline/README.md) , [`walletOnchainGiftActionOfferExpire`](../../constructor/walletOnchainGiftActionOfferExpire/README.md)

## Related

[`walletOnchainGiftActionOfferCancel`](../../constructor/walletOnchainGiftActionOfferCancel/README.md) , [`walletOnchainGiftActionOfferCreate`](../../constructor/walletOnchainGiftActionOfferCreate/README.md) , [`walletOnchainGiftActionOfferDecline`](../../constructor/walletOnchainGiftActionOfferDecline/README.md) , [`walletOnchainGiftActionOfferExpire`](../../constructor/walletOnchainGiftActionOfferExpire/README.md) , [`walletOnchainGiftActionBuy`](../../constructor/walletOnchainGiftActionBuy/README.md) , [`walletOnchainGiftActionDelist`](../../constructor/walletOnchainGiftActionDelist/README.md) , [`messageActionStarGiftOnchainOffer`](../../constructor/messageActionStarGiftOnchainOffer/README.md) , [`walletOnchainGiftActionChangePrice`](../../constructor/walletOnchainGiftActionChangePrice/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
