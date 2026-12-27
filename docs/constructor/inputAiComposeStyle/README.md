[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / inputAiComposeStyle

# inputAiComposeStyle

```tl
inputAiComposeStyle#a82101f0 flags:# emojify:flags.2?true proofread:flags.3?true tone:flags.0?InputAiComposeTone to_lang:flags.1?string = InputAiComposeStyle;
```

* ID : `#a82101f0`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/inputAiComposeStyle/](https://tl.liveproto.dev/constructor/inputAiComposeStyle/)
* Telegram docs : [core.telegram.org/constructor/inputAiComposeStyle](https://core.telegram.org/constructor/inputAiComposeStyle)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `emojify` | `true` | Flag `flags.2` |  |
| `proofread` | `true` | Flag `flags.3` |  |
| `tone` | [`InputAiComposeTone`](../../type/InputAiComposeTone/README.md) | Optional `flags.0` |  |
| `to_lang` | `string` | Optional `flags.1` |  |

## Type

[`InputAiComposeStyle`](../../type/InputAiComposeStyle/README.md)

## Related

[`inputAiComposeToneDefault`](../../constructor/inputAiComposeToneDefault/README.md) , [`inputAiComposeToneID`](../../constructor/inputAiComposeToneID/README.md) , [`inputAiComposeToneSlug`](../../constructor/inputAiComposeToneSlug/README.md) , [`inputAiComposeToneSingleUse`](../../constructor/inputAiComposeToneSingleUse/README.md) , [`aiComposeTone`](../../constructor/aiComposeTone/README.md) , [`aiComposeToneDefault`](../../constructor/aiComposeToneDefault/README.md) , [`aiComposeToneExample`](../../constructor/aiComposeToneExample/README.md) , [`updateAiComposeTones`](../../constructor/updateAiComposeTones/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
