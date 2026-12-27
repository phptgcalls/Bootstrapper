[Overview](../../README.md) / [Constructors](../../constructors.md) / [payments](../../constructors.md#payments) / starGiftOnchainOfferTxMessage

# payments.starGiftOnchainOfferTxMessage

```tl
payments.starGiftOnchainOfferTxMessage#889c8615 flags:# destination:string value:long mode:int body:bytes init_state:flags.0?payments.StarGiftOnchainOfferTxInitState = payments.StarGiftOnchainOfferTxMessage;
```

* ID : `#889c8615`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/payments.starGiftOnchainOfferTxMessage/](https://tl.liveproto.dev/constructor/payments.starGiftOnchainOfferTxMessage/)
* Telegram docs : [core.telegram.org/constructor/payments.starGiftOnchainOfferTxMessage](https://core.telegram.org/constructor/payments.starGiftOnchainOfferTxMessage)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `destination` | `string` | Required |  |
| `value` | `long` | Required |  |
| `mode` | `int` | Required |  |
| `body` | `bytes` | Required |  |
| `init_state` | [`payments.StarGiftOnchainOfferTxInitState`](../../type/payments.StarGiftOnchainOfferTxInitState/README.md) | Optional `flags.0` |  |

## Type

[`payments.StarGiftOnchainOfferTxMessage`](../../type/payments.StarGiftOnchainOfferTxMessage/README.md)

## Related

[`payments.starGiftOnchainOfferTx`](../../constructor/payments.starGiftOnchainOfferTx/README.md) , [`payments.starGiftOnchainOfferTxInitState`](../../constructor/payments.starGiftOnchainOfferTxInitState/README.md) , [`payments.starGiftOnchainSalePayload`](../../constructor/payments.starGiftOnchainSalePayload/README.md) , [`payments.starGiftOnchainFixedSalePayload`](../../constructor/payments.starGiftOnchainFixedSalePayload/README.md) , [`payments.starGifts`](../../constructor/payments.starGifts/README.md) , [`payments.resaleStarGifts`](../../constructor/payments.resaleStarGifts/README.md) , [`payments.savedStarGifts`](../../constructor/payments.savedStarGifts/README.md) , [`payments.starGiftCollections`](../../constructor/payments.starGiftCollections/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
