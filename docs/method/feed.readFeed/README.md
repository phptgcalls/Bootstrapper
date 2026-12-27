[Overview](../../README.md) / [Methods](../../methods.md) / [feed](../../methods.md#feed) / readFeed

# feed.readFeed

```tl
feed.readFeed#b436c1ff filter_id:int max_position:FeedPosition = Updates;
```

* ID : `#b436c1ff`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/method/feed.readFeed/](https://tl.liveproto.dev/method/feed.readFeed/)
* Telegram docs : [core.telegram.org/method/feed.readFeed](https://core.telegram.org/method/feed.readFeed)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `filter_id` | `int` | Required |  |
| `max_position` | [`FeedPosition`](../../type/FeedPosition/README.md) | Required |  |

## Result

[`Updates`](../../type/Updates/README.md)

Constructors that can be returned : [`updatesTooLong`](../../constructor/updatesTooLong/README.md) , [`updateShortMessage`](../../constructor/updateShortMessage/README.md) , [`updateShortChatMessage`](../../constructor/updateShortChatMessage/README.md) , [`updateShort`](../../constructor/updateShort/README.md) , [`updatesCombined`](../../constructor/updatesCombined/README.md) , [`updates`](../../constructor/updates/README.md) , [`updateShortSentMessage`](../../constructor/updateShortSentMessage/README.md)

## Related

[`feed.getFeed`](../../method/feed.getFeed/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
