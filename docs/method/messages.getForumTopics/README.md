[Overview](../../README.md) / [Methods](../../methods.md) / [messages](../../methods.md#messages) / getForumTopics

# messages.getForumTopics

Get topics of a forum

```tl
messages.getForumTopics#c68c219a flags:# peer:InputPeer q:flags.0?string icon_emoji_id:flags.1?long closed:flags.2?Bool offset_date:int offset_id:int offset_topic:int limit:int = messages.ForumTopics;
```

* ID : `#c68c219a`
* Schema : API , Layer 238
* Added : [Layer 216](../../layer/216/README.md)
* Who can use the method : Accounts only
* LiveProto TL : [tl.liveproto.dev/method/messages.getForumTopics/](https://tl.liveproto.dev/method/messages.getForumTopics/)
* Telegram docs : [core.telegram.org/method/messages.getForumTopics](https://core.telegram.org/method/messages.getForumTopics)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field | Flags, see TL conditional fields |
| `peer` | [`InputPeer`](../../type/InputPeer/README.md) | Required | The supergroup forum, private chat (for forum-enabled bots) or bot forum (for users) where the topic is located. |
| `q` | `string` | Optional `flags.0` | Search query |
| `icon_emoji_id` | `long` | Optional `flags.1` |  |
| `closed` | [`Bool`](../../type/Bool/README.md) | Optional `flags.2` |  |
| `offset_date` | `int` | Required | Offsets for pagination, for more info click here, date of the last message of the last found topic. Use 0 or any date in the future to get results from the last topic. |
| `offset_id` | `int` | Required | Offsets for pagination, for more info click here, ID of the last message of the last found topic (or initially 0). |
| `offset_topic` | `int` | Required | Offsets for pagination, for more info click here, ID of the last found topic (or initially 0). |
| `limit` | `int` | Required | Maximum number of results to return, see pagination. For optimal performance, the number of returned topics is chosen by the server and can be smaller than the specified limit. |

## Result

[`messages.ForumTopics`](../../type/messages.ForumTopics/README.md)

Constructors that can be returned : [`messages.forumTopics`](../../constructor/messages.forumTopics/README.md)

## Possible errors

| Code | Error | Description |
| --- | --- | --- |
| 400 | `CHANNEL_FORUM_MISSING` | This supergroup is not a forum. |
| 400 | `CHANNEL_INVALID` | The provided channel is invalid. |

## Related

[`messages.getForumTopicsByID`](../../method/messages.getForumTopicsByID/README.md) , [`messages.createForumTopic`](../../method/messages.createForumTopic/README.md) , [`messages.editForumTopic`](../../method/messages.editForumTopic/README.md) , [`messages.reorderPinnedForumTopics`](../../method/messages.reorderPinnedForumTopics/README.md) , [`messages.updatePinnedForumTopic`](../../method/messages.updatePinnedForumTopic/README.md) , [`messages.deleteTopicHistory`](../../method/messages.deleteTopicHistory/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Changed
* [Layer 216](../../layer/216/README.md) : Added
