[Overview](../../README.md) / [Methods](../../methods.md) / [feed](../../methods.md#feed) / setChannelHidden

# feed.setChannelHidden

```tl
feed.setChannelHidden#1e9646f1 channel:InputChannel hidden:Bool = Bool;
```

* ID : `#1e9646f1`
* Schema : API , Layer 238
* Added : [Layer 237](../../layer/237/README.md)
* LiveProto TL : [tl.liveproto.dev/method/feed.setChannelHidden/](https://tl.liveproto.dev/method/feed.setChannelHidden/)
* Telegram docs : [core.telegram.org/method/feed.setChannelHidden](https://core.telegram.org/method/feed.setChannelHidden)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `channel` | [`InputChannel`](../../type/InputChannel/README.md) | Required |  |
| `hidden` | [`Bool`](../../type/Bool/README.md) | Required |  |

## Result

[`Bool`](../../type/Bool/README.md)

Constructors that can be returned : [`boolFalse`](../../constructor/boolFalse/README.md) , [`boolTrue`](../../constructor/boolTrue/README.md)

## Related

[`feed.getHiddenChannels`](../../method/feed.getHiddenChannels/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Added
