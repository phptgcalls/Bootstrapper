[Overview](../../README.md) / [Types](../../types.md) / [global](../../types.md#global) / InputFeedEvent

# InputFeedEvent

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/InputFeedEvent/](https://tl.liveproto.dev/type/InputFeedEvent/)
* Telegram docs : [core.telegram.org/type/InputFeedEvent](https://core.telegram.org/type/InputFeedEvent)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`inputFeedEvent`](../../constructor/inputFeedEvent/README.md) | `#6f89170e` |  |

## Signature

```tl
inputFeedEvent#6f89170e peer:InputPeer msg_id:int action:string surface:string flags:# recommendation_id:flags.0?long recommendation_rank:flags.1?int recommendation_role:flags.2?string kind:flags.3?string duration_ms:flags.4?int event_time:flags.5?int random_id:flags.6?long = InputFeedEvent;
```

## Used by

### Accepted by 1

[`messages.reportFeedEvents`](../../method/messages.reportFeedEvents/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
