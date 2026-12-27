[Overview](../../README.md) / [Constructors](../../constructors.md) / [messages](../../constructors.md#messages) / peerDialogs

# messages.peerDialogs

Dialog info of multiple peers

```tl
messages.peerDialogs#a749f3e5 flags:# topics:flags.0?Vector<ForumTopic> dialogs:Vector<Dialog> messages:Vector<Message> chats:Vector<Chat> users:Vector<User> state:updates.State = messages.PeerDialogs;
```

* ID : `#a749f3e5`
* Schema : API , Layer 238
* Added : [Layer 52](../../layer/52/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/messages.peerDialogs/](https://tl.liveproto.dev/constructor/messages.peerDialogs/)
* Telegram docs : [core.telegram.org/constructor/messages.peerDialogs](https://core.telegram.org/constructor/messages.peerDialogs)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `topics` | `Vector<`[`ForumTopic`](../../type/ForumTopic/README.md)`>` | Optional `flags.0` |  |
| `dialogs` | `Vector<`[`Dialog`](../../type/Dialog/README.md)`>` | Required | Dialog info |
| `messages` | `Vector<`[`Message`](../../type/Message/README.md)`>` | Required | Messages mentioned in dialog info |
| `chats` | `Vector<`[`Chat`](../../type/Chat/README.md)`>` | Required | Chats |
| `users` | `Vector<`[`User`](../../type/User/README.md)`>` | Required | Users |
| `state` | [`updates.State`](../../type/updates.State/README.md) | Required | Current update state of dialog |

## Type

[`messages.PeerDialogs`](../../type/messages.PeerDialogs/README.md)

## Related

[`messages.dialogs`](../../constructor/messages.dialogs/README.md) , [`messages.dialogFilters`](../../constructor/messages.dialogFilters/README.md) , [`messages.dialogsSlice`](../../constructor/messages.dialogsSlice/README.md) , [`messages.peerSettings`](../../constructor/messages.peerSettings/README.md) , [`messages.savedDialogs`](../../constructor/messages.savedDialogs/README.md) , [`messages.dialogsNotModified`](../../constructor/messages.dialogsNotModified/README.md) , [`messages.savedDialogsSlice`](../../constructor/messages.savedDialogsSlice/README.md) , [`messages.checkedHistoryImportPeer`](../../constructor/messages.checkedHistoryImportPeer/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Changed
* [Layer 52](../../layer/52/README.md) : Added
