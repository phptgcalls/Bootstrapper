[Overview](../../README.md) / [Methods](../../methods.md) / [account](../../methods.md#account) / reportSimBindDiagnostics

# account.reportSimBindDiagnostics

```tl
account.reportSimBindDiagnostics#12573e2 events:Vector<InputSimBindDiagnosticEvent> = Updates;
```

* ID : `#012573e2`
* Schema : API , Layer 238
* Added : [Layer 237](../../layer/237/README.md)
* LiveProto TL : [tl.liveproto.dev/method/account.reportSimBindDiagnostics/](https://tl.liveproto.dev/method/account.reportSimBindDiagnostics/)
* Telegram docs : [core.telegram.org/method/account.reportSimBindDiagnostics](https://core.telegram.org/method/account.reportSimBindDiagnostics)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `events` | `Vector<`[`InputSimBindDiagnosticEvent`](../../type/InputSimBindDiagnosticEvent/README.md)`>` | Required |  |

## Result

[`Updates`](../../type/Updates/README.md)

Constructors that can be returned : [`updatesTooLong`](../../constructor/updatesTooLong/README.md) , [`updateShortMessage`](../../constructor/updateShortMessage/README.md) , [`updateShortChatMessage`](../../constructor/updateShortChatMessage/README.md) , [`updateShort`](../../constructor/updateShort/README.md) , [`updatesCombined`](../../constructor/updatesCombined/README.md) , [`updates`](../../constructor/updates/README.md) , [`updateShortSentMessage`](../../constructor/updateShortSentMessage/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Added
