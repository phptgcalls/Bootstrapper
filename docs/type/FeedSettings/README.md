[Overview](../../README.md) / [Types](../../types.md) / [global](../../types.md#global) / FeedSettings

# FeedSettings

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/FeedSettings/](https://tl.liveproto.dev/type/FeedSettings/)
* Telegram docs : [core.telegram.org/type/FeedSettings](https://core.telegram.org/type/FeedSettings)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`feedSettings`](../../constructor/feedSettings/README.md) | `#721251fe` |  |

## Signature

```tl
feedSettings#721251fe flags:# exclude_archive:flags.0?true open_added:flags.1?true expanded_view:flags.4?true filter_ids:Vector<int> for_you_translate_to_lang:flags.2?string for_you_do_not_translate_langs:flags.3?Vector<string> = FeedSettings;
```

## Used by

### Returned by 4

[`feed.getSettings`](../../method/feed.getSettings/README.md) , [`feed.setExpandedView`](../../method/feed.setExpandedView/README.md) , [`feed.setForYouSettings`](../../method/feed.setForYouSettings/README.md) , [`feed.setSelectedTab`](../../method/feed.setSelectedTab/README.md)

### Contained in 3

[`feed.feedMessages`](../../constructor/feed.feedMessages/README.md) , [`feed.feedMessagesNotModified`](../../constructor/feed.feedMessagesNotModified/README.md) , [`updateForYouSettings`](../../constructor/updateForYouSettings/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Added
