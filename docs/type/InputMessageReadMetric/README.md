[Overview](../../README.md) / [Types](../../types.md) / [global](../../types.md#global) / InputMessageReadMetric

# InputMessageReadMetric

Read metric for a single message exposure, describing how long the message was visible in the chat viewport

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/InputMessageReadMetric/](https://tl.liveproto.dev/type/InputMessageReadMetric/)
* Telegram docs : [core.telegram.org/type/InputMessageReadMetric](https://core.telegram.org/type/InputMessageReadMetric)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`inputMessageReadMetric`](../../constructor/inputMessageReadMetric/README.md) | `#ea8fc40d` | Read metric for a single message exposure, describing how long the message was visible in the chat viewport |

## Signature

```tl
inputMessageReadMetric#ea8fc40d msg_id:int view_id:long time_in_view_ms:int active_time_in_view_ms:int height_to_viewport_ratio_permille:int seen_range_ratio_permille:int flags:# recommendation_id:flags.0?long recommendation_rank:flags.1?int recommendation_role:flags.2?string surface:flags.3?string event_time:flags.4?int = InputMessageReadMetric;
```

## Used by

### Accepted by 1

[`messages.reportReadMetrics`](../../method/messages.reportReadMetrics/README.md)

## Layer history

* [Layer 224](../../layer/224/README.md) : Added
