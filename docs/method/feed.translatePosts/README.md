[Overview](../../README.md) / [Methods](../../methods.md) / [feed](../../methods.md#feed) / translatePosts

# feed.translatePosts

```tl
feed.translatePosts#e6d7795e posts:Vector<InputFeedPost> to_lang:string = messages.TranslatedText;
```

* ID : `#e6d7795e`
* Schema : API , Layer 238
* Added : [Layer 237](../../layer/237/README.md)
* LiveProto TL : [tl.liveproto.dev/method/feed.translatePosts/](https://tl.liveproto.dev/method/feed.translatePosts/)
* Telegram docs : [core.telegram.org/method/feed.translatePosts](https://core.telegram.org/method/feed.translatePosts)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `posts` | `Vector<`[`InputFeedPost`](../../type/InputFeedPost/README.md)`>` | Required |  |
| `to_lang` | `string` | Required |  |

## Result

[`messages.TranslatedText`](../../type/messages.TranslatedText/README.md)

Constructors that can be returned : [`messages.translateResult`](../../constructor/messages.translateResult/README.md)

## Related

[`feed.dislikePost`](../../method/feed.dislikePost/README.md) , [`feed.likePost`](../../method/feed.likePost/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Added
