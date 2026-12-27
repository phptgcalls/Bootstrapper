[Overview](../../README.md) / [Constructors](../../constructors.md) / [payments](../../constructors.md#payments) / starGiftOnchainSalePayload

# payments.starGiftOnchainSalePayload

```tl
payments.starGiftOnchainSalePayload#3d1356f0 flags:# gasless_available:flags.0?true nft_address:string amount:long payload:bytes = payments.StarGiftOnchainSalePayload;
```

* ID : `#3d1356f0`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/payments.starGiftOnchainSalePayload/](https://tl.liveproto.dev/constructor/payments.starGiftOnchainSalePayload/)
* Telegram docs : [core.telegram.org/constructor/payments.starGiftOnchainSalePayload](https://core.telegram.org/constructor/payments.starGiftOnchainSalePayload)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `gasless_available` | `true` | Flag `flags.0` |  |
| `nft_address` | `string` | Required |  |
| `amount` | `long` | Required |  |
| `payload` | `bytes` | Required |  |

## Type

[`payments.StarGiftOnchainSalePayload`](../../type/payments.StarGiftOnchainSalePayload/README.md)

Other constructors of this type : [`payments.starGiftOnchainFixedSalePayload`](../../constructor/payments.starGiftOnchainFixedSalePayload/README.md)

## Related

[`payments.starGiftOnchainFixedSalePayload`](../../constructor/payments.starGiftOnchainFixedSalePayload/README.md) , [`payments.starGiftDepositPayload`](../../constructor/payments.starGiftDepositPayload/README.md) , [`payments.starGiftOnchainOfferTx`](../../constructor/payments.starGiftOnchainOfferTx/README.md) , [`payments.starGiftOnchainOfferTxMessage`](../../constructor/payments.starGiftOnchainOfferTxMessage/README.md) , [`payments.starGiftOnchainOfferTxInitState`](../../constructor/payments.starGiftOnchainOfferTxInitState/README.md) , [`payments.starGifts`](../../constructor/payments.starGifts/README.md) , [`payments.resaleStarGifts`](../../constructor/payments.resaleStarGifts/README.md) , [`payments.savedStarGifts`](../../constructor/payments.savedStarGifts/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
