[Overview](../../README.md) / [Types](../../types.md) / [feed](../../types.md#feed) / ForYouFeed

# feed.ForYouFeed

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/feed.ForYouFeed/](https://tl.liveproto.dev/type/feed.ForYouFeed/)
* Telegram docs : [core.telegram.org/type/feed.ForYouFeed](https://core.telegram.org/type/feed.ForYouFeed)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`feed.forYouFeed`](../../constructor/feed.forYouFeed/README.md) | `#bea16ebd` |  |

## Signature

```tl
feed.forYouFeed#bea16ebd flags:# items:Vector<FeedItem> chats:Vector<Chat> users:Vector<User> recommendation_id:flags.0?long = feed.ForYouFeed;
```

## Used by

### Returned by 1

[`feed.getForYou`](../../method/feed.getForYou/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
