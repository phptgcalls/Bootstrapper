[Overview](../../README.md) / [Constructors](../../constructors.md) / [feed](../../constructors.md#feed) / forYouFeed

# feed.forYouFeed

```tl
feed.forYouFeed#bea16ebd flags:# items:Vector<FeedItem> chats:Vector<Chat> users:Vector<User> recommendation_id:flags.0?long = feed.ForYouFeed;
```

* ID : `#bea16ebd`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/feed.forYouFeed/](https://tl.liveproto.dev/constructor/feed.forYouFeed/)
* Telegram docs : [core.telegram.org/constructor/feed.forYouFeed](https://core.telegram.org/constructor/feed.forYouFeed)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `items` | `Vector<`[`FeedItem`](../../type/FeedItem/README.md)`>` | Required |  |
| `chats` | `Vector<`[`Chat`](../../type/Chat/README.md)`>` | Required |  |
| `users` | `Vector<`[`User`](../../type/User/README.md)`>` | Required |  |
| `recommendation_id` | `long` | Optional `flags.0` |  |

## Type

[`feed.ForYouFeed`](../../type/feed.ForYouFeed/README.md)

## Related

[`feed.feedMessages`](../../constructor/feed.feedMessages/README.md) , [`feed.feedMessagesNotModified`](../../constructor/feed.feedMessagesNotModified/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
