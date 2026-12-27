[Overview](../../README.md) / [Methods](../../methods.md) / [payments](../../methods.md#payments) / cancelStarGiftOnchainOffer

# payments.cancelStarGiftOnchainOffer

```tl
payments.cancelStarGiftOnchainOffer#1c12babc offer_msg_id:int = payments.StarGiftOnchainOfferTx;
```

* ID : `#1c12babc`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/method/payments.cancelStarGiftOnchainOffer/](https://tl.liveproto.dev/method/payments.cancelStarGiftOnchainOffer/)
* Telegram docs : [core.telegram.org/method/payments.cancelStarGiftOnchainOffer](https://core.telegram.org/method/payments.cancelStarGiftOnchainOffer)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `offer_msg_id` | `int` | Required |  |

## Result

[`payments.StarGiftOnchainOfferTx`](../../type/payments.StarGiftOnchainOfferTx/README.md)

Constructors that can be returned : [`payments.starGiftOnchainOfferTx`](../../constructor/payments.starGiftOnchainOfferTx/README.md)

## Related

[`payments.acceptStarGiftOnchainOffer`](../../method/payments.acceptStarGiftOnchainOffer/README.md) , [`payments.declineStarGiftOnchainOffer`](../../method/payments.declineStarGiftOnchainOffer/README.md) , [`payments.sendStarGiftOnchainOffer`](../../method/payments.sendStarGiftOnchainOffer/README.md) , [`payments.cancelStarGiftOnchainSale`](../../method/payments.cancelStarGiftOnchainSale/README.md) , [`payments.buyStarGiftOnchain`](../../method/payments.buyStarGiftOnchain/README.md) , [`payments.resolveStarGiftOffer`](../../method/payments.resolveStarGiftOffer/README.md) , [`payments.sendStarGiftOffer`](../../method/payments.sendStarGiftOffer/README.md) , [`payments.updateStarGiftOnchainPrice`](../../method/payments.updateStarGiftOnchainPrice/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
