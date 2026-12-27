[Overview](../../README.md) / [Methods](../../methods.md) / [feed](../../methods.md#feed) / dislikePost

# feed.dislikePost

```tl
feed.dislikePost#4d70175c peer:InputPeer msg_id:int = Bool;
```

* ID : `#4d70175c`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/method/feed.dislikePost/](https://tl.liveproto.dev/method/feed.dislikePost/)
* Telegram docs : [core.telegram.org/method/feed.dislikePost](https://core.telegram.org/method/feed.dislikePost)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `peer` | [`InputPeer`](../../type/InputPeer/README.md) | Required |  |
| `msg_id` | `int` | Required |  |

## Result

[`Bool`](../../type/Bool/README.md)

Constructors that can be returned : [`boolFalse`](../../constructor/boolFalse/README.md) , [`boolTrue`](../../constructor/boolTrue/README.md)

## Related

[`feed.likePost`](../../method/feed.likePost/README.md) , [`feed.translatePosts`](../../method/feed.translatePosts/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
