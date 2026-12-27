[Overview](../../README.md) / [Methods](../../methods.md) / [feed](../../methods.md#feed) / getFeed

# feed.getFeed

```tl
feed.getFeed#9be28f71 flags:# offset_to_max_read:flags.3?true filter_id:int settings:flags.4?FeedSourcesSettings offset_position:flags.0?FeedPosition add_offset:int limit:int max_position:flags.1?FeedPosition min_position:flags.2?FeedPosition hash:long = feed.FeedMessages;
```

* ID : `#9be28f71`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/method/feed.getFeed/](https://tl.liveproto.dev/method/feed.getFeed/)
* Telegram docs : [core.telegram.org/method/feed.getFeed](https://core.telegram.org/method/feed.getFeed)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `offset_to_max_read` | `true` | Flag `flags.3` |  |
| `filter_id` | `int` | Required |  |
| `settings` | [`FeedSourcesSettings`](../../type/FeedSourcesSettings/README.md) | Optional `flags.4` |  |
| `offset_position` | [`FeedPosition`](../../type/FeedPosition/README.md) | Optional `flags.0` |  |
| `add_offset` | `int` | Required |  |
| `limit` | `int` | Required |  |
| `max_position` | [`FeedPosition`](../../type/FeedPosition/README.md) | Optional `flags.1` |  |
| `min_position` | [`FeedPosition`](../../type/FeedPosition/README.md) | Optional `flags.2` |  |
| `hash` | `long` | Required |  |

## Result

[`feed.FeedMessages`](../../type/feed.FeedMessages/README.md)

Constructors that can be returned : [`feed.feedMessagesNotModified`](../../constructor/feed.feedMessagesNotModified/README.md) , [`feed.feedMessages`](../../constructor/feed.feedMessages/README.md)

## Related

[`feed.readFeed`](../../method/feed.readFeed/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Changed
* [Layer 235](../../layer/235/README.md) : Added
