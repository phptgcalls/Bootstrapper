[Overview](../../README.md) / [Methods](../../methods.md) / [bots](../../methods.md#bots) / getProfileWidgetQueryAnswer

# bots.getProfileWidgetQueryAnswer

```tl
bots.getProfileWidgetQueryAnswer#85748074 bot:InputUser query_type:WidgetQueryType data:bytes = messages.BotWidgetQueryAnswer;
```

* ID : `#85748074`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/method/bots.getProfileWidgetQueryAnswer/](https://tl.liveproto.dev/method/bots.getProfileWidgetQueryAnswer/)
* Telegram docs : [core.telegram.org/method/bots.getProfileWidgetQueryAnswer](https://core.telegram.org/method/bots.getProfileWidgetQueryAnswer)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `bot` | [`InputUser`](../../type/InputUser/README.md) | Required |  |
| `query_type` | [`WidgetQueryType`](../../type/WidgetQueryType/README.md) | Required |  |
| `data` | `bytes` | Required |  |

## Result

[`messages.BotWidgetQueryAnswer`](../../type/messages.BotWidgetQueryAnswer/README.md)

Constructors that can be returned : [`messages.botWidgetQueryAnswer`](../../constructor/messages.botWidgetQueryAnswer/README.md)

## Related

[`bots.getProfileWidgetPublicData`](../../method/bots.getProfileWidgetPublicData/README.md) , [`bots.answerWebhookJSONQuery`](../../method/bots.answerWebhookJSONQuery/README.md) , [`bots.editProfileWidgetData`](../../method/bots.editProfileWidgetData/README.md) , [`bots.editProfileWidgetChatData`](../../method/bots.editProfileWidgetChatData/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
