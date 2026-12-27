[Overview](../../README.md) / [Types](../../types.md) / [feed](../../types.md#feed) / FeedMessages

# feed.FeedMessages

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/feed.FeedMessages/](https://tl.liveproto.dev/type/feed.FeedMessages/)
* Telegram docs : [core.telegram.org/type/feed.FeedMessages](https://core.telegram.org/type/feed.FeedMessages)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`feed.feedMessagesNotModified`](../../constructor/feed.feedMessagesNotModified/README.md) | `#c7a196e2` |  |
| [`feed.feedMessages`](../../constructor/feed.feedMessages/README.md) | `#b5704d14` |  |

## Signature

```tl
feed.feedMessagesNotModified#c7a196e2 settings:FeedSettings = feed.FeedMessages;
feed.feedMessages#b5704d14 flags:# settings:FeedSettings max_position:flags.0?FeedPosition min_position:flags.1?FeedPosition read_max_position:flags.2?FeedPosition messages:Vector<Message> chats:Vector<Chat> users:Vector<User> = feed.FeedMessages;
```

## Used by

### Returned by 1

[`feed.getFeed`](../../method/feed.getFeed/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
