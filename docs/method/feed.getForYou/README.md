[Overview](../../README.md) / [Methods](../../methods.md) / [feed](../../methods.md#feed) / getForYou

# feed.getForYou

```tl
feed.getForYou#33b8e5eb flags:# refresh:flags.1?true query:flags.0?string limit:int = feed.ForYouFeed;
```

* ID : `#33b8e5eb`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/method/feed.getForYou/](https://tl.liveproto.dev/method/feed.getForYou/)
* Telegram docs : [core.telegram.org/method/feed.getForYou](https://core.telegram.org/method/feed.getForYou)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `refresh` | `true` | Flag `flags.1` |  |
| `query` | `string` | Optional `flags.0` |  |
| `limit` | `int` | Required |  |

## Result

[`feed.ForYouFeed`](../../type/feed.ForYouFeed/README.md)

Constructors that can be returned : [`feed.forYouFeed`](../../constructor/feed.forYouFeed/README.md)

## Related

[`feed.setForYouSettings`](../../method/feed.setForYouSettings/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
