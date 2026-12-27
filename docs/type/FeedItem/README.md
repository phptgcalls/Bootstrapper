[Overview](../../README.md) / [Types](../../types.md) / [global](../../types.md#global) / FeedItem

# FeedItem

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/FeedItem/](https://tl.liveproto.dev/type/FeedItem/)
* Telegram docs : [core.telegram.org/type/FeedItem](https://core.telegram.org/type/FeedItem)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`feedItemMessage`](../../constructor/feedItemMessage/README.md) | `#7e73b3a5` |  |
| [`feedItemMessageGroup`](../../constructor/feedItemMessageGroup/README.md) | `#652f4c71` |  |
| [`feedItemInterestCategories`](../../constructor/feedItemInterestCategories/README.md) | `#6be7187b` |  |

## Signature

```tl
feedItemMessage#7e73b3a5 message:Message = FeedItem;
feedItemMessageGroup#652f4c71 messages:Vector<Message> = FeedItem;
feedItemInterestCategories#6be7187b = FeedItem;
```

## Used by

### Contained in 1

[`feed.forYouFeed`](../../constructor/feed.forYouFeed/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
