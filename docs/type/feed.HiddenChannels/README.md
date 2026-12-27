[Overview](../../README.md) / [Types](../../types.md) / [feed](../../types.md#feed) / HiddenChannels

# feed.HiddenChannels

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/feed.HiddenChannels/](https://tl.liveproto.dev/type/feed.HiddenChannels/)
* Telegram docs : [core.telegram.org/type/feed.HiddenChannels](https://core.telegram.org/type/feed.HiddenChannels)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`feed.hiddenChannels`](../../constructor/feed.hiddenChannels/README.md) | `#0a5c48fa` |  |

## Signature

```tl
feed.hiddenChannels#a5c48fa count:int items:Vector<feed.HiddenChannel> chats:Vector<Chat> users:Vector<User> next_offset:string = feed.HiddenChannels;
```

## Used by

### Returned by 1

[`feed.getHiddenChannels`](../../method/feed.getHiddenChannels/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Added
