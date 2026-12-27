[Overview](../../README.md) / [Methods](../../methods.md) / [payments](../../methods.md#payments) / updateStarGiftOnchainPrice

# payments.updateStarGiftOnchainPrice

```tl
payments.updateStarGiftOnchainPrice#c240e3cf slug:string amount:long = payments.StarGiftOnchainSalePayload;
```

* ID : `#c240e3cf`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/method/payments.updateStarGiftOnchainPrice/](https://tl.liveproto.dev/method/payments.updateStarGiftOnchainPrice/)
* Telegram docs : [core.telegram.org/method/payments.updateStarGiftOnchainPrice](https://core.telegram.org/method/payments.updateStarGiftOnchainPrice)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `slug` | `string` | Required |  |
| `amount` | `long` | Required |  |

## Result

[`payments.StarGiftOnchainSalePayload`](../../type/payments.StarGiftOnchainSalePayload/README.md)

Constructors that can be returned : [`payments.starGiftOnchainSalePayload`](../../constructor/payments.starGiftOnchainSalePayload/README.md) , [`payments.starGiftOnchainFixedSalePayload`](../../constructor/payments.starGiftOnchainFixedSalePayload/README.md)

## Related

[`payments.updateStarGiftPrice`](../../method/payments.updateStarGiftPrice/README.md) , [`payments.buyStarGiftOnchain`](../../method/payments.buyStarGiftOnchain/README.md) , [`payments.acceptStarGiftOnchainOffer`](../../method/payments.acceptStarGiftOnchainOffer/README.md) , [`payments.cancelStarGiftOnchainOffer`](../../method/payments.cancelStarGiftOnchainOffer/README.md) , [`payments.cancelStarGiftOnchainSale`](../../method/payments.cancelStarGiftOnchainSale/README.md) , [`payments.declineStarGiftOnchainOffer`](../../method/payments.declineStarGiftOnchainOffer/README.md) , [`payments.sendStarGiftOnchainOffer`](../../method/payments.sendStarGiftOnchainOffer/README.md) , [`payments.updateStarGiftCollection`](../../method/payments.updateStarGiftCollection/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
