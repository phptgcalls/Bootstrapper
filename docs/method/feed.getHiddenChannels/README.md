[Overview](../../README.md) / [Methods](../../methods.md) / [feed](../../methods.md#feed) / getHiddenChannels

# feed.getHiddenChannels

```tl
feed.getHiddenChannels#ed7bf82b flags:# query:flags.0?string offset:string limit:int = feed.HiddenChannels;
```

* ID : `#ed7bf82b`
* Schema : API , Layer 238
* Added : [Layer 237](../../layer/237/README.md)
* LiveProto TL : [tl.liveproto.dev/method/feed.getHiddenChannels/](https://tl.liveproto.dev/method/feed.getHiddenChannels/)
* Telegram docs : [core.telegram.org/method/feed.getHiddenChannels](https://core.telegram.org/method/feed.getHiddenChannels)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `query` | `string` | Optional `flags.0` |  |
| `offset` | `string` | Required |  |
| `limit` | `int` | Required |  |

## Result

[`feed.HiddenChannels`](../../type/feed.HiddenChannels/README.md)

Constructors that can be returned : [`feed.hiddenChannels`](../../constructor/feed.hiddenChannels/README.md)

## Related

[`feed.setChannelHidden`](../../method/feed.setChannelHidden/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Added
