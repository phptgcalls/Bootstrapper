[Overview](../../README.md) / [Methods](../../methods.md) / [messages](../../methods.md#messages) / receivedQueue

# messages.receivedQueue

Confirms receipt of messages in a secret chat by client, cancels push notifications. The method returns a list of random\_ids of messages for which push notifications were cancelled.

```tl
messages.receivedQueue#55a5bb66 max_qts:int = Vector<long>;
```

* ID : `#55a5bb66`
* Schema : API , Layer 238
* Added : [Layer 8](../../layer/8/README.md)
* Who can use the method : Accounts only
* LiveProto TL : [tl.liveproto.dev/method/messages.receivedQueue/](https://tl.liveproto.dev/method/messages.receivedQueue/)
* Telegram docs : [core.telegram.org/method/messages.receivedQueue](https://core.telegram.org/method/messages.receivedQueue)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `max_qts` | `int` | Required | Maximum qts value available at the client |

## Result

`Vector<long>`

## Possible errors

| Code | Error | Description |
| --- | --- | --- |
| 400 | `MAX_QTS_INVALID` | The specified max\_qts is invalid. |
| 500 | `MSG_WAIT_FAILED` | A waiting call returned an error. |

## Related

[`messages.receivedMessages`](../../method/messages.receivedMessages/README.md)

## Layer history

* [Layer 8](../../layer/8/README.md) : Added
