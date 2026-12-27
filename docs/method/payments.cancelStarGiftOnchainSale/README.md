[Overview](../../README.md) / [Methods](../../methods.md) / [payments](../../methods.md#payments) / cancelStarGiftOnchainSale

# payments.cancelStarGiftOnchainSale

```tl
payments.cancelStarGiftOnchainSale#a24f493a slug:string = payments.StarGiftOnchainSalePayload;
```

* ID : `#a24f493a`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/method/payments.cancelStarGiftOnchainSale/](https://tl.liveproto.dev/method/payments.cancelStarGiftOnchainSale/)
* Telegram docs : [core.telegram.org/method/payments.cancelStarGiftOnchainSale](https://core.telegram.org/method/payments.cancelStarGiftOnchainSale)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `slug` | `string` | Required |  |

## Result

[`payments.StarGiftOnchainSalePayload`](../../type/payments.StarGiftOnchainSalePayload/README.md)

Constructors that can be returned : [`payments.starGiftOnchainSalePayload`](../../constructor/payments.starGiftOnchainSalePayload/README.md) , [`payments.starGiftOnchainFixedSalePayload`](../../constructor/payments.starGiftOnchainFixedSalePayload/README.md)

## Related

[`payments.cancelStarGiftOnchainOffer`](../../method/payments.cancelStarGiftOnchainOffer/README.md) , [`payments.buyStarGiftOnchain`](../../method/payments.buyStarGiftOnchain/README.md) , [`payments.acceptStarGiftOnchainOffer`](../../method/payments.acceptStarGiftOnchainOffer/README.md) , [`payments.declineStarGiftOnchainOffer`](../../method/payments.declineStarGiftOnchainOffer/README.md) , [`payments.sendStarGiftOnchainOffer`](../../method/payments.sendStarGiftOnchainOffer/README.md) , [`payments.updateStarGiftOnchainPrice`](../../method/payments.updateStarGiftOnchainPrice/README.md) , [`payments.convertStarGift`](../../method/payments.convertStarGift/README.md) , [`payments.craftStarGift`](../../method/payments.craftStarGift/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
