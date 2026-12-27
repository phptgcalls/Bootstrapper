[Overview](../../README.md) / [Methods](../../methods.md) / [aicompose](../../methods.md#aicompose) / setChatStyle

# aicompose.setChatStyle

```tl
aicompose.setChatStyle#5d9939c0 flags:# peer:InputPeer style:flags.0?InputAiComposeStyle = Bool;
```

* ID : `#5d9939c0`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/method/aicompose.setChatStyle/](https://tl.liveproto.dev/method/aicompose.setChatStyle/)
* Telegram docs : [core.telegram.org/method/aicompose.setChatStyle](https://core.telegram.org/method/aicompose.setChatStyle)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `peer` | [`InputPeer`](../../type/InputPeer/README.md) | Required |  |
| `style` | [`InputAiComposeStyle`](../../type/InputAiComposeStyle/README.md) | Optional `flags.0` |  |

## Result

[`Bool`](../../type/Bool/README.md)

Constructors that can be returned : [`boolFalse`](../../constructor/boolFalse/README.md) , [`boolTrue`](../../constructor/boolTrue/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
