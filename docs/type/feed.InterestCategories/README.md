[Overview](../../README.md) / [Types](../../types.md) / [feed](../../types.md#feed) / InterestCategories

# feed.InterestCategories

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/feed.InterestCategories/](https://tl.liveproto.dev/type/feed.InterestCategories/)
* Telegram docs : [core.telegram.org/type/feed.InterestCategories](https://core.telegram.org/type/feed.InterestCategories)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`feed.interestCategoriesNotModified`](../../constructor/feed.interestCategoriesNotModified/README.md) | `#79cf2195` |  |
| [`feed.interestCategories`](../../constructor/feed.interestCategories/README.md) | `#ecb62fa0` |  |

## Signature

```tl
feed.interestCategoriesNotModified#79cf2195 = feed.InterestCategories;
feed.interestCategories#ecb62fa0 categories:Vector<feed.InterestCategory> selected:Vector<int> = feed.InterestCategories;
```

## Used by

### Returned by 1

[`feed.getInterestCategories`](../../method/feed.getInterestCategories/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
