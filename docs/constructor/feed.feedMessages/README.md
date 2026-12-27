[Overview](../../README.md) / [Constructors](../../constructors.md) / [feed](../../constructors.md#feed) / feedMessages

# feed.feedMessages

```tl
feed.feedMessages#b5704d14 flags:# settings:FeedSettings max_position:flags.0?FeedPosition min_position:flags.1?FeedPosition read_max_position:flags.2?FeedPosition messages:Vector<Message> chats:Vector<Chat> users:Vector<User> = feed.FeedMessages;
```

* ID : `#b5704d14`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/feed.feedMessages/](https://tl.liveproto.dev/constructor/feed.feedMessages/)
* Telegram docs : [core.telegram.org/constructor/feed.feedMessages](https://core.telegram.org/constructor/feed.feedMessages)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `settings` | [`FeedSettings`](../../type/FeedSettings/README.md) | Required |  |
| `max_position` | [`FeedPosition`](../../type/FeedPosition/README.md) | Optional `flags.0` |  |
| `min_position` | [`FeedPosition`](../../type/FeedPosition/README.md) | Optional `flags.1` |  |
| `read_max_position` | [`FeedPosition`](../../type/FeedPosition/README.md) | Optional `flags.2` |  |
| `messages` | `Vector<`[`Message`](../../type/Message/README.md)`>` | Required |  |
| `chats` | `Vector<`[`Chat`](../../type/Chat/README.md)`>` | Required |  |
| `users` | `Vector<`[`User`](../../type/User/README.md)`>` | Required |  |

## Type

[`feed.FeedMessages`](../../type/feed.FeedMessages/README.md)

Other constructors of this type : [`feed.feedMessagesNotModified`](../../constructor/feed.feedMessagesNotModified/README.md)

## Related

[`feed.feedMessagesNotModified`](../../constructor/feed.feedMessagesNotModified/README.md) , [`feed.forYouFeed`](../../constructor/feed.forYouFeed/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Changed
* [Layer 235](../../layer/235/README.md) : Added
