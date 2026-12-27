[Overview](../../README.md) / [Methods](../../methods.md) / [payments](../../methods.md#payments) / declineStarGiftOnchainOffer

# payments.declineStarGiftOnchainOffer

```tl
payments.declineStarGiftOnchainOffer#5a1186a6 offer_msg_id:int = Updates;
```

* ID : `#5a1186a6`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/method/payments.declineStarGiftOnchainOffer/](https://tl.liveproto.dev/method/payments.declineStarGiftOnchainOffer/)
* Telegram docs : [core.telegram.org/method/payments.declineStarGiftOnchainOffer](https://core.telegram.org/method/payments.declineStarGiftOnchainOffer)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `offer_msg_id` | `int` | Required |  |

## Result

[`Updates`](../../type/Updates/README.md)

Constructors that can be returned : [`updatesTooLong`](../../constructor/updatesTooLong/README.md) , [`updateShortMessage`](../../constructor/updateShortMessage/README.md) , [`updateShortChatMessage`](../../constructor/updateShortChatMessage/README.md) , [`updateShort`](../../constructor/updateShort/README.md) , [`updatesCombined`](../../constructor/updatesCombined/README.md) , [`updates`](../../constructor/updates/README.md) , [`updateShortSentMessage`](../../constructor/updateShortSentMessage/README.md)

## Related

[`payments.acceptStarGiftOnchainOffer`](../../method/payments.acceptStarGiftOnchainOffer/README.md) , [`payments.cancelStarGiftOnchainOffer`](../../method/payments.cancelStarGiftOnchainOffer/README.md) , [`payments.sendStarGiftOnchainOffer`](../../method/payments.sendStarGiftOnchainOffer/README.md) , [`payments.buyStarGiftOnchain`](../../method/payments.buyStarGiftOnchain/README.md) , [`payments.resolveStarGiftOffer`](../../method/payments.resolveStarGiftOffer/README.md) , [`payments.sendStarGiftOffer`](../../method/payments.sendStarGiftOffer/README.md) , [`payments.cancelStarGiftOnchainSale`](../../method/payments.cancelStarGiftOnchainSale/README.md) , [`payments.updateStarGiftOnchainPrice`](../../method/payments.updateStarGiftOnchainPrice/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
