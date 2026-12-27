[Overview](../../README.md) / [Types](../../types.md) / [updates](../../types.md#updates) / ChannelDifference

# updates.ChannelDifference

Contains the difference (new messages) between our local channel state and the remote state

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/updates.ChannelDifference/](https://tl.liveproto.dev/type/updates.ChannelDifference/)
* Telegram docs : [core.telegram.org/type/updates.ChannelDifference](https://core.telegram.org/type/updates.ChannelDifference)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`updates.channelDifferenceEmpty`](../../constructor/updates.channelDifferenceEmpty/README.md) | `#3e11affb` | There are no new updates |
| [`updates.channelDifferenceTooLong`](../../constructor/updates.channelDifferenceTooLong/README.md) | `#15b37781` | The passed pts is too old: one or more updates starting from the specified PTS were deleted from the message box of this channel |
| [`updates.channelDifference`](../../constructor/updates.channelDifference/README.md) | `#d29de13d` | The new updates |

## Signature

```tl
updates.channelDifferenceEmpty#3e11affb flags:# final:flags.0?true pts:int timeout:flags.1?int = updates.ChannelDifference;
updates.channelDifferenceTooLong#15b37781 flags:# final:flags.0?true timeout:flags.1?int topics:flags.2?Vector<ForumTopic> dialog:Dialog messages:Vector<Message> chats:Vector<Chat> users:Vector<User> = updates.ChannelDifference;
updates.channelDifference#d29de13d flags:# final:flags.0?true pts:int timeout:flags.1?int topics:flags.2?Vector<ForumTopic> new_messages:Vector<Message> other_updates:Vector<Update> chats:Vector<Chat> users:Vector<User> = updates.ChannelDifference;
```

## Used by

### Returned by 1

[`updates.getChannelDifference`](../../method/updates.getChannelDifference/README.md)

## Layer history

* [Layer 38](../../layer/38/README.md) : Added
