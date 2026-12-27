[Overview](../../README.md) / [Methods](../../methods.md) / [payments](../../methods.md#payments) / getResaleStarGiftsMerged

# payments.getResaleStarGiftsMerged

```tl
payments.getResaleStarGiftsMerged#6d2df2ad flags:# sort_by_price:flags.1?true sort_by_num:flags.2?true sort_desc:flags.4?true stars_only:flags.5?true ton_only:flags.6?true attributes_hash:flags.0?long gift_ids:Vector<long> attributes:flags.3?Vector<StarGiftAttributeId> query:flags.7?string offset:string limit:int = payments.ResaleStarGifts;
```

* ID : `#6d2df2ad`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/method/payments.getResaleStarGiftsMerged/](https://tl.liveproto.dev/method/payments.getResaleStarGiftsMerged/)
* Telegram docs : [core.telegram.org/method/payments.getResaleStarGiftsMerged](https://core.telegram.org/method/payments.getResaleStarGiftsMerged)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `sort_by_price` | `true` | Flag `flags.1` |  |
| `sort_by_num` | `true` | Flag `flags.2` |  |
| `sort_desc` | `true` | Flag `flags.4` |  |
| `stars_only` | `true` | Flag `flags.5` |  |
| `ton_only` | `true` | Flag `flags.6` |  |
| `attributes_hash` | `long` | Optional `flags.0` |  |
| `gift_ids` | `Vector<long>` | Required |  |
| `attributes` | `Vector<`[`StarGiftAttributeId`](../../type/StarGiftAttributeId/README.md)`>` | Optional `flags.3` |  |
| `query` | `string` | Optional `flags.7` |  |
| `offset` | `string` | Required |  |
| `limit` | `int` | Required |  |

## Result

[`payments.ResaleStarGifts`](../../type/payments.ResaleStarGifts/README.md)

Constructors that can be returned : [`payments.resaleStarGifts`](../../constructor/payments.resaleStarGifts/README.md)

## Related

[`payments.getResaleStarGifts`](../../method/payments.getResaleStarGifts/README.md) , [`payments.getStarGifts`](../../method/payments.getStarGifts/README.md) , [`payments.getCraftStarGifts`](../../method/payments.getCraftStarGifts/README.md) , [`payments.getSavedStarGift`](../../method/payments.getSavedStarGift/README.md) , [`payments.getSavedStarGifts`](../../method/payments.getSavedStarGifts/README.md) , [`payments.getStarGiftCollections`](../../method/payments.getStarGiftCollections/README.md) , [`payments.getStarsGiftOptions`](../../method/payments.getStarsGiftOptions/README.md) , [`payments.getUniqueStarGift`](../../method/payments.getUniqueStarGift/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
