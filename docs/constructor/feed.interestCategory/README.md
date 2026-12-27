[Overview](../../README.md) / [Constructors](../../constructors.md) / [feed](../../constructors.md#feed) / interestCategory

# feed.interestCategory

```tl
feed.interestCategory#6c4666e3 flags:# id:int title:string emoji:flags.0?string emoji_document_id:flags.1?long = feed.InterestCategory;
```

* ID : `#6c4666e3`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/feed.interestCategory/](https://tl.liveproto.dev/constructor/feed.interestCategory/)
* Telegram docs : [core.telegram.org/constructor/feed.interestCategory](https://core.telegram.org/constructor/feed.interestCategory)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `id` | `int` | Required |  |
| `title` | `string` | Required |  |
| `emoji` | `string` | Optional `flags.0` |  |
| `emoji_document_id` | `long` | Optional `flags.1` |  |

## Type

[`feed.InterestCategory`](../../type/feed.InterestCategory/README.md)

## Related

[`feed.interestCategories`](../../constructor/feed.interestCategories/README.md) , [`feed.interestCategoriesNotModified`](../../constructor/feed.interestCategoriesNotModified/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
