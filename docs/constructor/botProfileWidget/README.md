[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / botProfileWidget

# botProfileWidget

```tl
botProfileWidget#7c1a8022 flags:# can_query:flags.0?true background_query:flags.1?true payload:bytes public_data:flags.2?string public_data_hash:flags.2?long chat_data:flags.3?string = BotProfileWidget;
```

* ID : `#7c1a8022`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/botProfileWidget/](https://tl.liveproto.dev/constructor/botProfileWidget/)
* Telegram docs : [core.telegram.org/constructor/botProfileWidget](https://core.telegram.org/constructor/botProfileWidget)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `can_query` | `true` | Flag `flags.0` |  |
| `background_query` | `true` | Flag `flags.1` |  |
| `payload` | `bytes` | Required |  |
| `public_data` | `string` | Optional `flags.2` |  |
| `public_data_hash` | `long` | Optional `flags.2` |  |
| `chat_data` | `string` | Optional `flags.3` |  |

## Type

[`BotProfileWidget`](../../type/BotProfileWidget/README.md)

## Related

[`updateBotProfileWidget`](../../constructor/updateBotProfileWidget/README.md) , [`updateBotProfileWidgetData`](../../constructor/updateBotProfileWidgetData/README.md) , [`updateBotProfileWidgetQuery`](../../constructor/updateBotProfileWidgetQuery/README.md) , [`botInlineMessageWidget`](../../constructor/botInlineMessageWidget/README.md) , [`updateBotWidgetQuery`](../../constructor/updateBotWidgetQuery/README.md) , [`inputBotInlineMessageWidget`](../../constructor/inputBotInlineMessageWidget/README.md) , [`updateBotWidgetCopyQuery`](../../constructor/updateBotWidgetCopyQuery/README.md) , [`updateInlineBotWidgetQuery`](../../constructor/updateInlineBotWidgetQuery/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
