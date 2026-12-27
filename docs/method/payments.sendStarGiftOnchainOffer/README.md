[Overview](../../README.md) / [Methods](../../methods.md) / [payments](../../methods.md#payments) / sendStarGiftOnchainOffer

# payments.sendStarGiftOnchainOffer

```tl
payments.sendStarGiftOnchainOffer#b57d903e slug:string amount:long duration:int random_id:long = payments.StarGiftOnchainOfferTx;
```

* ID : `#b57d903e`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/method/payments.sendStarGiftOnchainOffer/](https://tl.liveproto.dev/method/payments.sendStarGiftOnchainOffer/)
* Telegram docs : [core.telegram.org/method/payments.sendStarGiftOnchainOffer](https://core.telegram.org/method/payments.sendStarGiftOnchainOffer)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `slug` | `string` | Required |  |
| `amount` | `long` | Required |  |
| `duration` | `int` | Required |  |
| `random_id` | `long` | Required |  |

## Result

[`payments.StarGiftOnchainOfferTx`](../../type/payments.StarGiftOnchainOfferTx/README.md)

Constructors that can be returned : [`payments.starGiftOnchainOfferTx`](../../constructor/payments.starGiftOnchainOfferTx/README.md)

## Related

[`payments.acceptStarGiftOnchainOffer`](../../method/payments.acceptStarGiftOnchainOffer/README.md) , [`payments.cancelStarGiftOnchainOffer`](../../method/payments.cancelStarGiftOnchainOffer/README.md) , [`payments.declineStarGiftOnchainOffer`](../../method/payments.declineStarGiftOnchainOffer/README.md) , [`payments.sendStarGiftOffer`](../../method/payments.sendStarGiftOffer/README.md) , [`payments.buyStarGiftOnchain`](../../method/payments.buyStarGiftOnchain/README.md) , [`payments.resolveStarGiftOffer`](../../method/payments.resolveStarGiftOffer/README.md) , [`payments.cancelStarGiftOnchainSale`](../../method/payments.cancelStarGiftOnchainSale/README.md) , [`payments.updateStarGiftOnchainPrice`](../../method/payments.updateStarGiftOnchainPrice/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
