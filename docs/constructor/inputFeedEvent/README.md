[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / inputFeedEvent

# inputFeedEvent

```tl
inputFeedEvent#6f89170e peer:InputPeer msg_id:int action:string surface:string flags:# recommendation_id:flags.0?long recommendation_rank:flags.1?int recommendation_role:flags.2?string kind:flags.3?string duration_ms:flags.4?int event_time:flags.5?int random_id:flags.6?long = InputFeedEvent;
```

* ID : `#6f89170e`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/inputFeedEvent/](https://tl.liveproto.dev/constructor/inputFeedEvent/)
* Telegram docs : [core.telegram.org/constructor/inputFeedEvent](https://core.telegram.org/constructor/inputFeedEvent)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `peer` | [`InputPeer`](../../type/InputPeer/README.md) | Required |  |
| `msg_id` | `int` | Required |  |
| `action` | `string` | Required |  |
| `surface` | `string` | Required |  |
| `flags` | `#` | Bit field |  |
| `recommendation_id` | `long` | Optional `flags.0` |  |
| `recommendation_rank` | `int` | Optional `flags.1` |  |
| `recommendation_role` | `string` | Optional `flags.2` |  |
| `kind` | `string` | Optional `flags.3` |  |
| `duration_ms` | `int` | Optional `flags.4` |  |
| `event_time` | `int` | Optional `flags.5` |  |
| `random_id` | `long` | Optional `flags.6` |  |

## Type

[`InputFeedEvent`](../../type/InputFeedEvent/README.md)

## Related

[`inputAppEvent`](../../constructor/inputAppEvent/README.md) , [`inputFeedPost`](../../constructor/inputFeedPost/README.md) , [`inputFeedPostText`](../../constructor/inputFeedPostText/README.md) , [`inputSimBindDiagnosticEvent`](../../constructor/inputSimBindDiagnosticEvent/README.md) , [`feedPosition`](../../constructor/feedPosition/README.md) , [`feedSettings`](../../constructor/feedSettings/README.md) , [`inputChannel`](../../constructor/inputChannel/README.md) , [`inputDocument`](../../constructor/inputDocument/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
