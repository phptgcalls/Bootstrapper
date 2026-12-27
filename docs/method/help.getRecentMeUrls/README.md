[Overview](../../README.md) / [Methods](../../methods.md) / [help](../../methods.md#help) / getRecentMeUrls

# help.getRecentMeUrls

Get recently used t.me links.

```tl
help.getRecentMeUrls#3dc0f114 referer:string = help.RecentMeUrls;
```

* ID : `#3dc0f114`
* Schema : API , Layer 238
* Added : [Layer 72](../../layer/72/README.md)
* Who can use the method : Accounts only
* LiveProto TL : [tl.liveproto.dev/method/help.getRecentMeUrls/](https://tl.liveproto.dev/method/help.getRecentMeUrls/)
* Telegram docs : [core.telegram.org/method/help.getRecentMeUrls](https://core.telegram.org/method/help.getRecentMeUrls)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `referer` | `string` | Required | Referrer |

## Result

[`help.RecentMeUrls`](../../type/help.RecentMeUrls/README.md)

Constructors that can be returned : [`help.recentMeUrls`](../../constructor/help.recentMeUrls/README.md)

## Layer history

* [Layer 72](../../layer/72/README.md) : Added
