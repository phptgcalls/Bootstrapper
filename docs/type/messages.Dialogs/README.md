[Overview](../../README.md) / [Types](../../types.md) / [messages](../../types.md#messages) / Dialogs

# messages.Dialogs

Object contains a list of chats with messages and auxiliary data

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/messages.Dialogs/](https://tl.liveproto.dev/type/messages.Dialogs/)
* Telegram docs : [core.telegram.org/type/messages.Dialogs](https://core.telegram.org/type/messages.Dialogs)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`messages.dialogs`](../../constructor/messages.dialogs/README.md) | `#2dfdd993` | Full list of chats with messages and auxiliary data |
| [`messages.dialogsSlice`](../../constructor/messages.dialogsSlice/README.md) | `#d1747044` | Incomplete list of dialogs with messages and auxiliary data |
| [`messages.dialogsNotModified`](../../constructor/messages.dialogsNotModified/README.md) | `#f0e3e596` | Dialogs haven't changed |

## Signature

```tl
messages.dialogs#2dfdd993 flags:# topics:flags.0?Vector<ForumTopic> dialogs:Vector<Dialog> messages:Vector<Message> chats:Vector<Chat> users:Vector<User> = messages.Dialogs;
messages.dialogsSlice#d1747044 flags:# count:int topics:flags.0?Vector<ForumTopic> dialogs:Vector<Dialog> messages:Vector<Message> chats:Vector<Chat> users:Vector<User> = messages.Dialogs;
messages.dialogsNotModified#f0e3e596 count:int = messages.Dialogs;
```

## Used by

### Returned by 1

[`messages.getDialogs`](../../method/messages.getDialogs/README.md)

## Layer history

* [Layer 1](../../layer/1/README.md) : Added
