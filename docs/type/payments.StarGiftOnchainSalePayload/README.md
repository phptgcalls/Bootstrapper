[Overview](../../README.md) / [Types](../../types.md) / [payments](../../types.md#payments) / StarGiftOnchainSalePayload

# payments.StarGiftOnchainSalePayload

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/payments.StarGiftOnchainSalePayload/](https://tl.liveproto.dev/type/payments.StarGiftOnchainSalePayload/)
* Telegram docs : [core.telegram.org/type/payments.StarGiftOnchainSalePayload](https://core.telegram.org/type/payments.StarGiftOnchainSalePayload)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`payments.starGiftOnchainSalePayload`](../../constructor/payments.starGiftOnchainSalePayload/README.md) | `#3d1356f0` |  |
| [`payments.starGiftOnchainFixedSalePayload`](../../constructor/payments.starGiftOnchainFixedSalePayload/README.md) | `#82f9c2b7` |  |

## Signature

```tl
payments.starGiftOnchainSalePayload#3d1356f0 flags:# gasless_available:flags.0?true nft_address:string amount:long payload:bytes = payments.StarGiftOnchainSalePayload;
payments.starGiftOnchainFixedSalePayload#82f9c2b7 flags:# sale_address:string messages:Vector<payments.StarGiftOnchainOfferTxMessage> gasless_messages:flags.0?Vector<payments.StarGiftOnchainOfferTxMessage> = payments.StarGiftOnchainSalePayload;
```

## Used by

### Returned by 3

[`payments.buyStarGiftOnchain`](../../method/payments.buyStarGiftOnchain/README.md) , [`payments.cancelStarGiftOnchainSale`](../../method/payments.cancelStarGiftOnchainSale/README.md) , [`payments.updateStarGiftOnchainPrice`](../../method/payments.updateStarGiftOnchainPrice/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
