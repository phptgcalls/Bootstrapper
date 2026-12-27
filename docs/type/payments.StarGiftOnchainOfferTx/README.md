[Overview](../../README.md) / [Types](../../types.md) / [payments](../../types.md#payments) / StarGiftOnchainOfferTx

# payments.StarGiftOnchainOfferTx

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/payments.StarGiftOnchainOfferTx/](https://tl.liveproto.dev/type/payments.StarGiftOnchainOfferTx/)
* Telegram docs : [core.telegram.org/type/payments.StarGiftOnchainOfferTx](https://core.telegram.org/type/payments.StarGiftOnchainOfferTx)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`payments.starGiftOnchainOfferTx`](../../constructor/payments.starGiftOnchainOfferTx/README.md) | `#fe5681cf` |  |

## Signature

```tl
payments.starGiftOnchainOfferTx#fe5681cf flags:# offer_id:long offer_address:string expires_at:int message:payments.StarGiftOnchainOfferTxMessage gasless_message:flags.3?payments.StarGiftOnchainOfferTxMessage rent_budget:flags.0?long execution_allowance:flags.0?long forward_amount:flags.1?long fine:flags.2?long = payments.StarGiftOnchainOfferTx;
```

## Used by

### Returned by 3

[`payments.acceptStarGiftOnchainOffer`](../../method/payments.acceptStarGiftOnchainOffer/README.md) , [`payments.cancelStarGiftOnchainOffer`](../../method/payments.cancelStarGiftOnchainOffer/README.md) , [`payments.sendStarGiftOnchainOffer`](../../method/payments.sendStarGiftOnchainOffer/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
