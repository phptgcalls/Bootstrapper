[Overview](../../README.md) / [Methods](../../methods.md) / [bots](../../methods.md#bots) / editProfileWidgetChatData

# bots.editProfileWidgetChatData

```tl
bots.editProfileWidgetChatData#fcc22359 user_id:InputUser chat_data:string = Bool;
```

* ID : `#fcc22359`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/method/bots.editProfileWidgetChatData/](https://tl.liveproto.dev/method/bots.editProfileWidgetChatData/)
* Telegram docs : [core.telegram.org/method/bots.editProfileWidgetChatData](https://core.telegram.org/method/bots.editProfileWidgetChatData)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `user_id` | [`InputUser`](../../type/InputUser/README.md) | Required |  |
| `chat_data` | `string` | Required |  |

## Result

[`Bool`](../../type/Bool/README.md)

Constructors that can be returned : [`boolFalse`](../../constructor/boolFalse/README.md) , [`boolTrue`](../../constructor/boolTrue/README.md)

## Related

[`bots.editProfileWidgetData`](../../method/bots.editProfileWidgetData/README.md) , [`bots.getProfileWidgetPublicData`](../../method/bots.getProfileWidgetPublicData/README.md) , [`bots.getProfileWidgetQueryAnswer`](../../method/bots.getProfileWidgetQueryAnswer/README.md) , [`bots.setJoinChatResults`](../../method/bots.setJoinChatResults/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
