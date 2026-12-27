[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / inputMessageReadMetric

# inputMessageReadMetric

Read metric for a single message exposure, describing how long the message was visible in the chat viewport

```tl
inputMessageReadMetric#ea8fc40d msg_id:int view_id:long time_in_view_ms:int active_time_in_view_ms:int height_to_viewport_ratio_permille:int seen_range_ratio_permille:int flags:# recommendation_id:flags.0?long recommendation_rank:flags.1?int recommendation_role:flags.2?string surface:flags.3?string event_time:flags.4?int = InputMessageReadMetric;
```

* ID : `#ea8fc40d`
* Schema : API , Layer 238
* Added : [Layer 224](../../layer/224/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/inputMessageReadMetric/](https://tl.liveproto.dev/constructor/inputMessageReadMetric/)
* Telegram docs : [core.telegram.org/constructor/inputMessageReadMetric](https://core.telegram.org/constructor/inputMessageReadMetric)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `msg_id` | `int` | Required | ID of the message |
| `view_id` | `long` | Required | Random non-zero 64-bit ID generated for this exposure |
| `time_in_view_ms` | `int` | Required | Total exposure time in milliseconds of at least one pixel of the message, after the 300 ms entry grace period |
| `active_time_in_view_ms` | `int` | Required | Part of time\_in\_view\_ms accumulated while the user is active |
| `height_to_viewport_ratio_permille` | `int` | Required | round(max\_message\_height \* 1000 / max\_viewport\_height), may exceed 1000 when the message is taller than the viewport |
| `seen_range_ratio_permille` | `int` | Required | round(max\_seen\_vertical\_range \* 1000 / max\_message\_height), clamped to the 0–1000 range |
| `flags` | `#` | Bit field |  |
| `recommendation_id` | `long` | Optional `flags.0` |  |
| `recommendation_rank` | `int` | Optional `flags.1` |  |
| `recommendation_role` | `string` | Optional `flags.2` |  |
| `surface` | `string` | Optional `flags.3` |  |
| `event_time` | `int` | Optional `flags.4` |  |

## Type

[`InputMessageReadMetric`](../../type/InputMessageReadMetric/README.md)

## Related

[`inputInvoiceMessage`](../../constructor/inputInvoiceMessage/README.md) , [`inputMessageID`](../../constructor/inputMessageID/README.md) , [`inputMessagePinned`](../../constructor/inputMessagePinned/README.md) , [`inputRichMessage`](../../constructor/inputRichMessage/README.md) , [`inputBusinessAwayMessage`](../../constructor/inputBusinessAwayMessage/README.md) , [`inputBusinessGreetingMessage`](../../constructor/inputBusinessGreetingMessage/README.md) , [`inputChannelFromMessage`](../../constructor/inputChannelFromMessage/README.md) , [`inputMessageCallbackQuery`](../../constructor/inputMessageCallbackQuery/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Changed
* [Layer 224](../../layer/224/README.md) : Added
