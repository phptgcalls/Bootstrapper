[Overview](../../README.md) / [Methods](../../methods.md) / [auth](../../methods.md#auth) / exportLoginToken

# auth.exportLoginToken

Generate a login token, for login via QR code. The generated login token should be encoded using base64url, then shown as a tg://login?token=base64encodedtoken deep link in the QR code.

```tl
auth.exportLoginToken#b7e085fe api_id:int api_hash:string except_ids:Vector<long> = auth.LoginToken;
```

* ID : `#b7e085fe`
* Schema : API , Layer 238
* Added : [Layer 107](../../layer/107/README.md)
* Who can use the method : Accounts only
* LiveProto TL : [tl.liveproto.dev/method/auth.exportLoginToken/](https://tl.liveproto.dev/method/auth.exportLoginToken/)
* Telegram docs : [core.telegram.org/method/auth.exportLoginToken](https://core.telegram.org/method/auth.exportLoginToken)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `api_id` | `int` | Required | Application identifier (see. App configuration) |
| `api_hash` | `string` | Required | Application identifier hash (see. App configuration) |
| `except_ids` | `Vector<long>` | Required | List of already logged-in user IDs, to prevent logging in twice with the same user |

## Result

[`auth.LoginToken`](../../type/auth.LoginToken/README.md)

Constructors that can be returned : [`auth.loginToken`](../../constructor/auth.loginToken/README.md) , [`auth.loginTokenMigrateTo`](../../constructor/auth.loginTokenMigrateTo/README.md) , [`auth.loginTokenSuccess`](../../constructor/auth.loginTokenSuccess/README.md)

## Possible errors

| Code | Error | Description |
| --- | --- | --- |
| 400 | `API_ID_INVALID` | API ID invalid. |
| 400 | `API_ID_PUBLISHED_FLOOD` | This API id was published somewhere, you can't use it now. |
| 500 | `AUTH_RESTART` | Restart the authorization process. |

## Related

[`auth.acceptLoginToken`](../../method/auth.acceptLoginToken/README.md) , [`auth.importLoginToken`](../../method/auth.importLoginToken/README.md) , [`auth.finishPasskeyLogin`](../../method/auth.finishPasskeyLogin/README.md) , [`auth.initPasskeyLogin`](../../method/auth.initPasskeyLogin/README.md) , [`auth.resetLoginEmail`](../../method/auth.resetLoginEmail/README.md) , [`auth.cancelWebTokenAuthorization`](../../method/auth.cancelWebTokenAuthorization/README.md) , [`auth.finishFirebasePnvLogin`](../../method/auth.finishFirebasePnvLogin/README.md) , [`auth.importWebTokenAuthorization`](../../method/auth.importWebTokenAuthorization/README.md)

## Layer history

* [Layer 133](../../layer/133/README.md) : Changed
* [Layer 107](../../layer/107/README.md) : Added
