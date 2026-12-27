[Overview](../../README.md) / [Constructors](../../constructors.md) / [payments](../../constructors.md#payments) / starGiftOnchainOfferTx

# payments.starGiftOnchainOfferTx

```tl
payments.starGiftOnchainOfferTx#fe5681cf flags:# offer_id:long offer_address:string expires_at:int message:payments.StarGiftOnchainOfferTxMessage gasless_message:flags.3?payments.StarGiftOnchainOfferTxMessage rent_budget:flags.0?long execution_allowance:flags.0?long forward_amount:flags.1?long fine:flags.2?long = payments.StarGiftOnchainOfferTx;
```

* ID : `#fe5681cf`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/payments.starGiftOnchainOfferTx/](https://tl.liveproto.dev/constructor/payments.starGiftOnchainOfferTx/)
* Telegram docs : [core.telegram.org/constructor/payments.starGiftOnchainOfferTx](https://core.telegram.org/constructor/payments.starGiftOnchainOfferTx)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `offer_id` | `long` | Required |  |
| `offer_address` | `string` | Required |  |
| `expires_at` | `int` | Required |  |
| `message` | [`payments.StarGiftOnchainOfferTxMessage`](../../type/payments.StarGiftOnchainOfferTxMessage/README.md) | Required |  |
| `gasless_message` | [`payments.StarGiftOnchainOfferTxMessage`](../../type/payments.StarGiftOnchainOfferTxMessage/README.md) | Optional `flags.3` |  |
| `rent_budget` | `long` | Optional `flags.0` |  |
| `execution_allowance` | `long` | Optional `flags.0` |  |
| `forward_amount` | `long` | Optional `flags.1` |  |
| `fine` | `long` | Optional `flags.2` |  |

## Type

[`payments.StarGiftOnchainOfferTx`](../../type/payments.StarGiftOnchainOfferTx/README.md)

## Related

[`payments.starGiftOnchainOfferTxMessage`](../../constructor/payments.starGiftOnchainOfferTxMessage/README.md) , [`payments.starGiftOnchainOfferTxInitState`](../../constructor/payments.starGiftOnchainOfferTxInitState/README.md) , [`payments.starGiftOnchainSalePayload`](../../constructor/payments.starGiftOnchainSalePayload/README.md) , [`payments.starGiftOnchainFixedSalePayload`](../../constructor/payments.starGiftOnchainFixedSalePayload/README.md) , [`payments.starGifts`](../../constructor/payments.starGifts/README.md) , [`payments.resaleStarGifts`](../../constructor/payments.resaleStarGifts/README.md) , [`payments.savedStarGifts`](../../constructor/payments.savedStarGifts/README.md) , [`payments.starGiftCollections`](../../constructor/payments.starGiftCollections/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
