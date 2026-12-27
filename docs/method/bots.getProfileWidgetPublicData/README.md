[Overview](../../README.md) / [Methods](../../methods.md) / [bots](../../methods.md#bots) / getProfileWidgetPublicData

# bots.getProfileWidgetPublicData

```tl
bots.getProfileWidgetPublicData#72a0d773 bot:InputUser hash:long = messages.WidgetPublicData;
```

* ID : `#72a0d773`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/method/bots.getProfileWidgetPublicData/](https://tl.liveproto.dev/method/bots.getProfileWidgetPublicData/)
* Telegram docs : [core.telegram.org/method/bots.getProfileWidgetPublicData](https://core.telegram.org/method/bots.getProfileWidgetPublicData)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `bot` | [`InputUser`](../../type/InputUser/README.md) | Required |  |
| `hash` | `long` | Required |  |

## Result

[`messages.WidgetPublicData`](../../type/messages.WidgetPublicData/README.md)

Constructors that can be returned : [`messages.widgetPublicDataNotModified`](../../constructor/messages.widgetPublicDataNotModified/README.md) , [`messages.widgetPublicData`](../../constructor/messages.widgetPublicData/README.md)

## Related

[`bots.editProfileWidgetData`](../../method/bots.editProfileWidgetData/README.md) , [`bots.editProfileWidgetChatData`](../../method/bots.editProfileWidgetChatData/README.md) , [`bots.getProfileWidgetQueryAnswer`](../../method/bots.getProfileWidgetQueryAnswer/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
