[Overview](../../README.md) / [Methods](../../methods.md) / [messages](../../methods.md#messages) / inviteUsersToBot

# messages.inviteUsersToBot

```tl
messages.inviteUsersToBot#1db7effb bot:InputUser users:Vector<InputUser> = Bool;
```

* ID : `#1db7effb`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/method/messages.inviteUsersToBot/](https://tl.liveproto.dev/method/messages.inviteUsersToBot/)
* Telegram docs : [core.telegram.org/method/messages.inviteUsersToBot](https://core.telegram.org/method/messages.inviteUsersToBot)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `bot` | [`InputUser`](../../type/InputUser/README.md) | Required |  |
| `users` | `Vector<`[`InputUser`](../../type/InputUser/README.md)`>` | Required |  |

## Result

[`Bool`](../../type/Bool/README.md)

Constructors that can be returned : [`boolFalse`](../../constructor/boolFalse/README.md) , [`boolTrue`](../../constructor/boolTrue/README.md)

## Related

[`messages.startBot`](../../method/messages.startBot/README.md) , [`messages.addChatUser`](../../method/messages.addChatUser/README.md) , [`messages.checkChatInvite`](../../method/messages.checkChatInvite/README.md) , [`messages.deleteChatUser`](../../method/messages.deleteChatUser/README.md) , [`messages.exportChatInvite`](../../method/messages.exportChatInvite/README.md) , [`messages.getBotApp`](../../method/messages.getBotApp/README.md) , [`messages.importChatInvite`](../../method/messages.importChatInvite/README.md) , [`messages.deleteExportedChatInvite`](../../method/messages.deleteExportedChatInvite/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
