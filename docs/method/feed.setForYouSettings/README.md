[Overview](../../README.md) / [Methods](../../methods.md) / [feed](../../methods.md#feed) / setForYouSettings

# feed.setForYouSettings

```tl
feed.setForYouSettings#de270467 flags:# translate_to_lang:flags.0?string do_not_translate_langs:flags.1?Vector<string> = FeedSettings;
```

* ID : `#de270467`
* Schema : API , Layer 238
* Added : [Layer 237](../../layer/237/README.md)
* LiveProto TL : [tl.liveproto.dev/method/feed.setForYouSettings/](https://tl.liveproto.dev/method/feed.setForYouSettings/)
* Telegram docs : [core.telegram.org/method/feed.setForYouSettings](https://core.telegram.org/method/feed.setForYouSettings)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `translate_to_lang` | `string` | Optional `flags.0` |  |
| `do_not_translate_langs` | `Vector<string>` | Optional `flags.1` |  |

## Result

[`FeedSettings`](../../type/FeedSettings/README.md)

Constructors that can be returned : [`feedSettings`](../../constructor/feedSettings/README.md)

## Related

[`feed.getForYou`](../../method/feed.getForYou/README.md) , [`feed.getSettings`](../../method/feed.getSettings/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Added
