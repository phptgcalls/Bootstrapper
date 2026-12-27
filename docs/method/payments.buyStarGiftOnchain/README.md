[Overview](../../README.md) / [Methods](../../methods.md) / [payments](../../methods.md#payments) / buyStarGiftOnchain

# payments.buyStarGiftOnchain

```tl
payments.buyStarGiftOnchain#5c76a369 flags:# show_name:flags.2?true slug:string expected_amount:long peer:flags.0?InputPeer message:flags.1?TextWithEntities = payments.StarGiftOnchainSalePayload;
```

* ID : `#5c76a369`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/method/payments.buyStarGiftOnchain/](https://tl.liveproto.dev/method/payments.buyStarGiftOnchain/)
* Telegram docs : [core.telegram.org/method/payments.buyStarGiftOnchain](https://core.telegram.org/method/payments.buyStarGiftOnchain)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `show_name` | `true` | Flag `flags.2` |  |
| `slug` | `string` | Required |  |
| `expected_amount` | `long` | Required |  |
| `peer` | [`InputPeer`](../../type/InputPeer/README.md) | Optional `flags.0` |  |
| `message` | [`TextWithEntities`](../../type/TextWithEntities/README.md) | Optional `flags.1` |  |

## Result

[`payments.StarGiftOnchainSalePayload`](../../type/payments.StarGiftOnchainSalePayload/README.md)

Constructors that can be returned : [`payments.starGiftOnchainSalePayload`](../../constructor/payments.starGiftOnchainSalePayload/README.md) , [`payments.starGiftOnchainFixedSalePayload`](../../constructor/payments.starGiftOnchainFixedSalePayload/README.md)

## Related

[`payments.acceptStarGiftOnchainOffer`](../../method/payments.acceptStarGiftOnchainOffer/README.md) , [`payments.cancelStarGiftOnchainOffer`](../../method/payments.cancelStarGiftOnchainOffer/README.md) , [`payments.cancelStarGiftOnchainSale`](../../method/payments.cancelStarGiftOnchainSale/README.md) , [`payments.declineStarGiftOnchainOffer`](../../method/payments.declineStarGiftOnchainOffer/README.md) , [`payments.sendStarGiftOnchainOffer`](../../method/payments.sendStarGiftOnchainOffer/README.md) , [`payments.updateStarGiftOnchainPrice`](../../method/payments.updateStarGiftOnchainPrice/README.md) , [`payments.convertStarGift`](../../method/payments.convertStarGift/README.md) , [`payments.craftStarGift`](../../method/payments.craftStarGift/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
