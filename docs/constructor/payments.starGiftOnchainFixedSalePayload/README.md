[Overview](../../README.md) / [Constructors](../../constructors.md) / [payments](../../constructors.md#payments) / starGiftOnchainFixedSalePayload

# payments.starGiftOnchainFixedSalePayload

```tl
payments.starGiftOnchainFixedSalePayload#82f9c2b7 flags:# sale_address:string messages:Vector<payments.StarGiftOnchainOfferTxMessage> gasless_messages:flags.0?Vector<payments.StarGiftOnchainOfferTxMessage> = payments.StarGiftOnchainSalePayload;
```

* ID : `#82f9c2b7`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/payments.starGiftOnchainFixedSalePayload/](https://tl.liveproto.dev/constructor/payments.starGiftOnchainFixedSalePayload/)
* Telegram docs : [core.telegram.org/constructor/payments.starGiftOnchainFixedSalePayload](https://core.telegram.org/constructor/payments.starGiftOnchainFixedSalePayload)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `sale_address` | `string` | Required |  |
| `messages` | `Vector<`[`payments.StarGiftOnchainOfferTxMessage`](../../type/payments.StarGiftOnchainOfferTxMessage/README.md)`>` | Required |  |
| `gasless_messages` | `Vector<`[`payments.StarGiftOnchainOfferTxMessage`](../../type/payments.StarGiftOnchainOfferTxMessage/README.md)`>` | Optional `flags.0` |  |

## Type

[`payments.StarGiftOnchainSalePayload`](../../type/payments.StarGiftOnchainSalePayload/README.md)

Other constructors of this type : [`payments.starGiftOnchainSalePayload`](../../constructor/payments.starGiftOnchainSalePayload/README.md)

## Related

[`payments.starGiftOnchainSalePayload`](../../constructor/payments.starGiftOnchainSalePayload/README.md) , [`payments.starGiftDepositPayload`](../../constructor/payments.starGiftDepositPayload/README.md) , [`payments.starGiftOnchainOfferTx`](../../constructor/payments.starGiftOnchainOfferTx/README.md) , [`payments.starGiftOnchainOfferTxMessage`](../../constructor/payments.starGiftOnchainOfferTxMessage/README.md) , [`payments.starGiftOnchainOfferTxInitState`](../../constructor/payments.starGiftOnchainOfferTxInitState/README.md) , [`payments.starGifts`](../../constructor/payments.starGifts/README.md) , [`payments.resaleStarGifts`](../../constructor/payments.resaleStarGifts/README.md) , [`payments.savedStarGifts`](../../constructor/payments.savedStarGifts/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
