[Overview](../../README.md) / [Methods](../../methods.md) / [channels](../../methods.md#channels) / editChannelNews

# channels.editChannelNews

```tl
channels.editChannelNews#d704f985 channel:InputChannel news:Bool = Updates;
```

* ID : `#d704f985`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/method/channels.editChannelNews/](https://tl.liveproto.dev/method/channels.editChannelNews/)
* Telegram docs : [core.telegram.org/method/channels.editChannelNews](https://core.telegram.org/method/channels.editChannelNews)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `channel` | [`InputChannel`](../../type/InputChannel/README.md) | Required |  |
| `news` | [`Bool`](../../type/Bool/README.md) | Required |  |

## Result

[`Updates`](../../type/Updates/README.md)

Constructors that can be returned : [`updatesTooLong`](../../constructor/updatesTooLong/README.md) , [`updateShortMessage`](../../constructor/updateShortMessage/README.md) , [`updateShortChatMessage`](../../constructor/updateShortChatMessage/README.md) , [`updateShort`](../../constructor/updateShort/README.md) , [`updatesCombined`](../../constructor/updatesCombined/README.md) , [`updates`](../../constructor/updates/README.md) , [`updateShortSentMessage`](../../constructor/updateShortSentMessage/README.md)

## Related

[`channels.createChannel`](../../method/channels.createChannel/README.md) , [`channels.deleteChannel`](../../method/channels.deleteChannel/README.md) , [`channels.getChannels`](../../method/channels.getChannels/README.md) , [`channels.joinChannel`](../../method/channels.joinChannel/README.md) , [`channels.leaveChannel`](../../method/channels.leaveChannel/README.md) , [`channels.getChannelRecommendations`](../../method/channels.getChannelRecommendations/README.md) , [`channels.getFullChannel`](../../method/channels.getFullChannel/README.md) , [`channels.getInactiveChannels`](../../method/channels.getInactiveChannels/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
