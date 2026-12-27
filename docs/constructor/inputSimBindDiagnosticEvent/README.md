[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / inputSimBindDiagnosticEvent

# inputSimBindDiagnosticEvent

```tl
inputSimBindDiagnosticEvent#ca57b6f6 flags:# sim_present:flags.11?true sim_changed:flags.12?true event_id:string correlation_id:flags.14?string trigger:string network:string client_date:int subscriptions:flags.0?Vector<InputSimBindDiagnosticSubscription> active_subscription_count:flags.1?int background_seconds:flags.2?int check_duration_ms:flags.3?int reason:flags.4?string ui_event:flags.5?string local_bound_subscription_id:flags.6?int code_entry:flags.7?string retriever_result:flags.8?string retriever_error:flags.15?string cached_state_age_seconds:flags.9?int last_server_outcome:flags.10?string sim:flags.13?InputSimInfo = InputSimBindDiagnosticEvent;
```

* ID : `#ca57b6f6`
* Schema : API , Layer 238
* Added : [Layer 237](../../layer/237/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/inputSimBindDiagnosticEvent/](https://tl.liveproto.dev/constructor/inputSimBindDiagnosticEvent/)
* Telegram docs : [core.telegram.org/constructor/inputSimBindDiagnosticEvent](https://core.telegram.org/constructor/inputSimBindDiagnosticEvent)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `sim_present` | `true` | Flag `flags.11` |  |
| `sim_changed` | `true` | Flag `flags.12` |  |
| `event_id` | `string` | Required |  |
| `correlation_id` | `string` | Optional `flags.14` |  |
| `trigger` | `string` | Required |  |
| `network` | `string` | Required |  |
| `client_date` | `int` | Required |  |
| `subscriptions` | `Vector<`[`InputSimBindDiagnosticSubscription`](../../type/InputSimBindDiagnosticSubscription/README.md)`>` | Optional `flags.0` |  |
| `active_subscription_count` | `int` | Optional `flags.1` |  |
| `background_seconds` | `int` | Optional `flags.2` |  |
| `check_duration_ms` | `int` | Optional `flags.3` |  |
| `reason` | `string` | Optional `flags.4` |  |
| `ui_event` | `string` | Optional `flags.5` |  |
| `local_bound_subscription_id` | `int` | Optional `flags.6` |  |
| `code_entry` | `string` | Optional `flags.7` |  |
| `retriever_result` | `string` | Optional `flags.8` |  |
| `retriever_error` | `string` | Optional `flags.15` |  |
| `cached_state_age_seconds` | `int` | Optional `flags.9` |  |
| `last_server_outcome` | `string` | Optional `flags.10` |  |
| `sim` | [`InputSimInfo`](../../type/InputSimInfo/README.md) | Optional `flags.13` |  |

## Type

[`InputSimBindDiagnosticEvent`](../../type/InputSimBindDiagnosticEvent/README.md)

## Related

[`inputSimBindDiagnosticSubscription`](../../constructor/inputSimBindDiagnosticSubscription/README.md) , [`inputAppEvent`](../../constructor/inputAppEvent/README.md) , [`inputFeedEvent`](../../constructor/inputFeedEvent/README.md) , [`inputSimInfo`](../../constructor/inputSimInfo/README.md) , [`updateSimBindState`](../../constructor/updateSimBindState/README.md) , [`inputChannel`](../../constructor/inputChannel/README.md) , [`inputDocument`](../../constructor/inputDocument/README.md) , [`inputFile`](../../constructor/inputFile/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Added
