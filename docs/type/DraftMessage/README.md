[Overview](../../README.md) / [Types](../../types.md) / [global](../../types.md#global) / DraftMessage

# DraftMessage

Represents a message draft

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/DraftMessage/](https://tl.liveproto.dev/type/DraftMessage/)
* Telegram docs : [core.telegram.org/type/DraftMessage](https://core.telegram.org/type/DraftMessage)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`draftMessageEmpty`](../../constructor/draftMessageEmpty/README.md) | `#22c44bc8` | Empty draft |
| [`draftMessage`](../../constructor/draftMessage/README.md) | `#9cb1d4fa` | Represents a message draft |

## Signature

```tl
draftMessageEmpty#22c44bc8 flags:# date:flags.0?int ai_style:flags.1?InputAiComposeStyle = DraftMessage;
draftMessage#9cb1d4fa flags:# no_webpage:flags.1?true invert_media:flags.6?true reply_to:flags.4?InputReplyTo message:string entities:flags.3?Vector<MessageEntity> media:flags.5?InputMedia date:int effect:flags.7?long suggested_post:flags.8?SuggestedPost rich_message:flags.9?RichMessage ai_style:flags.10?InputAiComposeStyle = DraftMessage;
```

## Used by

### Contained in 4

[`dialog`](../../constructor/dialog/README.md) , [`forumTopic`](../../constructor/forumTopic/README.md) , [`monoForumDialog`](../../constructor/monoForumDialog/README.md) , [`updateDraftMessage`](../../constructor/updateDraftMessage/README.md)

## Layer history

* [Layer 53](../../layer/53/README.md) : Added
