[Overview](../../README.md) / [Types](../../types.md) / [global](../../types.md#global) / InputSimBindDiagnosticEvent

# InputSimBindDiagnosticEvent

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/InputSimBindDiagnosticEvent/](https://tl.liveproto.dev/type/InputSimBindDiagnosticEvent/)
* Telegram docs : [core.telegram.org/type/InputSimBindDiagnosticEvent](https://core.telegram.org/type/InputSimBindDiagnosticEvent)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`inputSimBindDiagnosticEvent`](../../constructor/inputSimBindDiagnosticEvent/README.md) | `#ca57b6f6` |  |

## Signature

```tl
inputSimBindDiagnosticEvent#ca57b6f6 flags:# sim_present:flags.11?true sim_changed:flags.12?true event_id:string correlation_id:flags.14?string trigger:string network:string client_date:int subscriptions:flags.0?Vector<InputSimBindDiagnosticSubscription> active_subscription_count:flags.1?int background_seconds:flags.2?int check_duration_ms:flags.3?int reason:flags.4?string ui_event:flags.5?string local_bound_subscription_id:flags.6?int code_entry:flags.7?string retriever_result:flags.8?string retriever_error:flags.15?string cached_state_age_seconds:flags.9?int last_server_outcome:flags.10?string sim:flags.13?InputSimInfo = InputSimBindDiagnosticEvent;
```

## Used by

### Accepted by 1

[`account.reportSimBindDiagnostics`](../../method/account.reportSimBindDiagnostics/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Added
