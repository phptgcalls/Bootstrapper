[Overview](../../README.md) / [Types](../../types.md) / [global](../../types.md#global) / InputFeedPost

# InputFeedPost

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/InputFeedPost/](https://tl.liveproto.dev/type/InputFeedPost/)
* Telegram docs : [core.telegram.org/type/InputFeedPost](https://core.telegram.org/type/InputFeedPost)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`inputFeedPost`](../../constructor/inputFeedPost/README.md) | `#86083459` |  |
| [`inputFeedPostText`](../../constructor/inputFeedPostText/README.md) | `#ebbccfce` |  |

## Signature

```tl
inputFeedPost#86083459 peer:InputPeer msg_id:int = InputFeedPost;
inputFeedPostText#ebbccfce text:TextWithEntities = InputFeedPost;
```

## Used by

### Accepted by 1

[`feed.translatePosts`](../../method/feed.translatePosts/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Added
