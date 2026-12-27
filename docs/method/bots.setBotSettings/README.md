[Overview](../../README.md) / [Methods](../../methods.md) / [bots](../../methods.md#bots) / setBotSettings

# bots.setBotSettings

```tl
bots.setBotSettings#7cc0c0ca flags:# bot:flags.0?InputUser inline_mode:flags.1?Bool inline_placeholder:flags.2?string inline_geo:flags.3?Bool inline_feedback:flags.4?int nochats:flags.5?Bool chat_history:flags.6?Bool business:flags.7?Bool can_manage_bots:flags.8?Bool guestchat:flags.9?Bool guard:flags.10?Bool forum_view:flags.11?Bool forum_can_manage_topics:flags.12?Bool forum_sidebar:flags.13?Bool bot_to_bot_communication_mode:flags.14?Bool callback_mode:flags.15?string = User;
```

* ID : `#7cc0c0ca`
* Schema : API , Layer 238
* Added : [Layer 235](../../layer/235/README.md)
* LiveProto TL : [tl.liveproto.dev/method/bots.setBotSettings/](https://tl.liveproto.dev/method/bots.setBotSettings/)
* Telegram docs : [core.telegram.org/method/bots.setBotSettings](https://core.telegram.org/method/bots.setBotSettings)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `bot` | [`InputUser`](../../type/InputUser/README.md) | Optional `flags.0` |  |
| `inline_mode` | [`Bool`](../../type/Bool/README.md) | Optional `flags.1` |  |
| `inline_placeholder` | `string` | Optional `flags.2` |  |
| `inline_geo` | [`Bool`](../../type/Bool/README.md) | Optional `flags.3` |  |
| `inline_feedback` | `int` | Optional `flags.4` |  |
| `nochats` | [`Bool`](../../type/Bool/README.md) | Optional `flags.5` |  |
| `chat_history` | [`Bool`](../../type/Bool/README.md) | Optional `flags.6` |  |
| `business` | [`Bool`](../../type/Bool/README.md) | Optional `flags.7` |  |
| `can_manage_bots` | [`Bool`](../../type/Bool/README.md) | Optional `flags.8` |  |
| `guestchat` | [`Bool`](../../type/Bool/README.md) | Optional `flags.9` |  |
| `guard` | [`Bool`](../../type/Bool/README.md) | Optional `flags.10` |  |
| `forum_view` | [`Bool`](../../type/Bool/README.md) | Optional `flags.11` |  |
| `forum_can_manage_topics` | [`Bool`](../../type/Bool/README.md) | Optional `flags.12` |  |
| `forum_sidebar` | [`Bool`](../../type/Bool/README.md) | Optional `flags.13` |  |
| `bot_to_bot_communication_mode` | [`Bool`](../../type/Bool/README.md) | Optional `flags.14` |  |
| `callback_mode` | `string` | Optional `flags.15` |  |

## Result

[`User`](../../type/User/README.md)

Constructors that can be returned : [`userEmpty`](../../constructor/userEmpty/README.md) , [`user`](../../constructor/user/README.md)

## Related

[`bots.setBotCommands`](../../method/bots.setBotCommands/README.md) , [`bots.setBotInfo`](../../method/bots.setBotInfo/README.md) , [`bots.setBotMenuButton`](../../method/bots.setBotMenuButton/README.md) , [`bots.createBot`](../../method/bots.createBot/README.md) , [`bots.setBotBroadcastDefaultAdminRights`](../../method/bots.setBotBroadcastDefaultAdminRights/README.md) , [`bots.setBotGroupDefaultAdminRights`](../../method/bots.setBotGroupDefaultAdminRights/README.md) , [`bots.editAccessSettings`](../../method/bots.editAccessSettings/README.md) , [`bots.exportBotToken`](../../method/bots.exportBotToken/README.md)

## Layer history

* [Layer 235](../../layer/235/README.md) : Added
