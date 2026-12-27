[Overview](../../README.md) / [Methods](../../methods.md) / [feed](../../methods.md#feed) / likePost

# feed.likePost

```tl
feed.likePost#1b4b627e peer:InputPeer msg_id:int = Bool;
```

* ID : `#1b4b627e`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/method/feed.likePost/](https://tl.liveproto.dev/method/feed.likePost/)
* Telegram docs : [core.telegram.org/method/feed.likePost](https://core.telegram.org/method/feed.likePost)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `peer` | [`InputPeer`](../../type/InputPeer/README.md) | Required |  |
| `msg_id` | `int` | Required |  |

## Result

[`Bool`](../../type/Bool/README.md)

Constructors that can be returned : [`boolFalse`](../../constructor/boolFalse/README.md) , [`boolTrue`](../../constructor/boolTrue/README.md)

## Related

[`feed.dislikePost`](../../method/feed.dislikePost/README.md) , [`feed.translatePosts`](../../method/feed.translatePosts/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
