[Overview](../../README.md) / [Methods](../../methods.md) / [account](../../methods.md#account) / getBotBusinessConnection

# account.getBotBusinessConnection

Bots may invoke this method to re-fetch the [updateBotBusinessConnect](../../constructor/updateBotBusinessConnect/README.md) constructor associated with a specific business connection\_id, see here for more info on connected business bots. This is needed for example for freshly logged in bots that are receiving some [updateBotNewBusinessMessage](../../constructor/updateBotNewBusinessMessage/README.md), etc. updates because some users have already connected to the bot before it could login. In this case, the bot is receiving messages from the business connection, but it hasn't cached the associated [updateBotBusinessConnect](../../constructor/updateBotBusinessConnect/README.md) with info about the connection (can it reply to messages? etc.) yet, and cannot receive the old ones because they were sent when the bot wasn't logged into the session yet. This method can be used to fetch info about a not-yet-cached business connection, and should not be invoked if the info is already cached or to fetch changes, as eventual changes will automatically be sent as new [updateBotBusinessConnect](../../constructor/updateBotBusinessConnect/README.md) updates to the bot using the usual update delivery methods .

```tl
account.getBotBusinessConnection#76a86270 connection_id:string = Updates;
```

* ID : `#76a86270`
* Schema : API , Layer 238
* Added : [Layer 177](../../layer/177/README.md)
* Who can use the method : Accounts and bots
* LiveProto TL : [tl.liveproto.dev/method/account.getBotBusinessConnection/](https://tl.liveproto.dev/method/account.getBotBusinessConnection/)
* Telegram docs : [core.telegram.org/method/account.getBotBusinessConnection](https://core.telegram.org/method/account.getBotBusinessConnection)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `connection_id` | `string` | Required | Business connection ID . |

## Result

[`Updates`](../../type/Updates/README.md)

Constructors that can be returned : [`updatesTooLong`](../../constructor/updatesTooLong/README.md) , [`updateShortMessage`](../../constructor/updateShortMessage/README.md) , [`updateShortChatMessage`](../../constructor/updateShortChatMessage/README.md) , [`updateShort`](../../constructor/updateShort/README.md) , [`updatesCombined`](../../constructor/updatesCombined/README.md) , [`updates`](../../constructor/updates/README.md) , [`updateShortSentMessage`](../../constructor/updateShortSentMessage/README.md)

## Possible errors

| Code | Error | Description |
| --- | --- | --- |
| 400 | `CONNECTION_ID_INVALID` | The specified connection ID is invalid. |

## Related

[`account.confirmBotConnection`](../../method/account.confirmBotConnection/README.md) , [`account.getConnectedBots`](../../method/account.getConnectedBots/README.md) , [`account.getBusinessChatLinks`](../../method/account.getBusinessChatLinks/README.md) , [`account.updateBusinessIntro`](../../method/account.updateBusinessIntro/README.md) , [`account.updateBusinessLocation`](../../method/account.updateBusinessLocation/README.md) , [`account.updateConnectedBot`](../../method/account.updateConnectedBot/README.md) , [`account.createBusinessChatLink`](../../method/account.createBusinessChatLink/README.md) , [`account.deleteBusinessChatLink`](../../method/account.deleteBusinessChatLink/README.md)

## Layer history

* [Layer 177](../../layer/177/README.md) : Added
