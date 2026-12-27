[Overview](../../README.md) / [Methods](../../methods.md) / [bots](../../methods.md#bots) / editProfileWidgetData

# bots.editProfileWidgetData

```tl
bots.editProfileWidgetData#35ff9572 flags:# cache_time:flags.0?int public_data:string = Bool;
```

* ID : `#35ff9572`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/method/bots.editProfileWidgetData/](https://tl.liveproto.dev/method/bots.editProfileWidgetData/)
* Telegram docs : [core.telegram.org/method/bots.editProfileWidgetData](https://core.telegram.org/method/bots.editProfileWidgetData)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `cache_time` | `int` | Optional `flags.0` |  |
| `public_data` | `string` | Required |  |

## Result

[`Bool`](../../type/Bool/README.md)

Constructors that can be returned : [`boolFalse`](../../constructor/boolFalse/README.md) , [`boolTrue`](../../constructor/boolTrue/README.md)

## Related

[`bots.editProfileWidgetChatData`](../../method/bots.editProfileWidgetChatData/README.md) , [`bots.getProfileWidgetPublicData`](../../method/bots.getProfileWidgetPublicData/README.md) , [`bots.getProfileWidgetQueryAnswer`](../../method/bots.getProfileWidgetQueryAnswer/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
