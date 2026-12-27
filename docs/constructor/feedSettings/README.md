[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / feedSettings

# feedSettings

```tl
feedSettings#721251fe flags:# exclude_archive:flags.0?true open_added:flags.1?true expanded_view:flags.4?true filter_ids:Vector<int> for_you_translate_to_lang:flags.2?string for_you_do_not_translate_langs:flags.3?Vector<string> = FeedSettings;
```

* ID : `#721251fe`
* Schema : API , Layer 238
* Added : [Layer 237](../../layer/237/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/feedSettings/](https://tl.liveproto.dev/constructor/feedSettings/)
* Telegram docs : [core.telegram.org/constructor/feedSettings](https://core.telegram.org/constructor/feedSettings)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `exclude_archive` | `true` | Flag `flags.0` |  |
| `open_added` | `true` | Flag `flags.1` |  |
| `expanded_view` | `true` | Flag `flags.4` |  |
| `filter_ids` | `Vector<int>` | Required |  |
| `for_you_translate_to_lang` | `string` | Optional `flags.2` |  |
| `for_you_do_not_translate_langs` | `Vector<string>` | Optional `flags.3` |  |

## Type

[`FeedSettings`](../../type/FeedSettings/README.md)

## Related

[`feedSourcesSettings`](../../constructor/feedSourcesSettings/README.md) , [`codeSettings`](../../constructor/codeSettings/README.md) , [`feedPosition`](../../constructor/feedPosition/README.md) , [`peerSettings`](../../constructor/peerSettings/README.md) , [`themeSettings`](../../constructor/themeSettings/README.md) , [`autoDownloadSettings`](../../constructor/autoDownloadSettings/README.md) , [`autoSaveSettings`](../../constructor/autoSaveSettings/README.md) , [`botAppSettings`](../../constructor/botAppSettings/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Added
