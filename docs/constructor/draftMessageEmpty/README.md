[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / draftMessageEmpty

# draftMessageEmpty

Empty draft

```tl
draftMessageEmpty#22c44bc8 flags:# date:flags.0?int ai_style:flags.1?InputAiComposeStyle = DraftMessage;
```

* ID : `#22c44bc8`
* Schema : API , Layer 238
* Added : [Layer 53](../../layer/53/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/draftMessageEmpty/](https://tl.liveproto.dev/constructor/draftMessageEmpty/)
* Telegram docs : [core.telegram.org/constructor/draftMessageEmpty](https://core.telegram.org/constructor/draftMessageEmpty)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field | Flags, see TL conditional fields |
| `date` | `int` | Optional `flags.0` | When was the draft last updated |
| `ai_style` | [`InputAiComposeStyle`](../../type/InputAiComposeStyle/README.md) | Optional `flags.1` |  |

## Type

[`DraftMessage`](../../type/DraftMessage/README.md)

Other constructors of this type : [`draftMessage`](../../constructor/draftMessage/README.md)

## Related

[`draftMessage`](../../constructor/draftMessage/README.md) , [`messageEmpty`](../../constructor/messageEmpty/README.md) , [`messageActionEmpty`](../../constructor/messageActionEmpty/README.md) , [`messageMediaEmpty`](../../constructor/messageMediaEmpty/README.md) , [`updateDraftMessage`](../../constructor/updateDraftMessage/README.md) , [`channelMessagesFilterEmpty`](../../constructor/channelMessagesFilterEmpty/README.md) , [`inputMessagesFilterEmpty`](../../constructor/inputMessagesFilterEmpty/README.md) , [`sendMessageStopDraftAction`](../../constructor/sendMessageStopDraftAction/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Changed
* [Layer 82](../../layer/82/README.md) : Changed
* [Layer 53](../../layer/53/README.md) : Added
