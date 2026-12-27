[Overview](../../README.md) / [Methods](../../methods.md) / [messages](../../methods.md#messages) / getAllDrafts

# messages.getAllDrafts

Return all message drafts. Returns all the latest [updateDraftMessage](../../constructor/updateDraftMessage/README.md) updates related to all chats with drafts.

```tl
messages.getAllDrafts#6a3f8d65 = Updates;
```

* ID : `#6a3f8d65`
* Schema : API , Layer 238
* Added : [Layer 53](../../layer/53/README.md)
* Who can use the method : Accounts only
* LiveProto TL : [tl.liveproto.dev/method/messages.getAllDrafts/](https://tl.liveproto.dev/method/messages.getAllDrafts/)
* Telegram docs : [core.telegram.org/method/messages.getAllDrafts](https://core.telegram.org/method/messages.getAllDrafts)

## Result

[`Updates`](../../type/Updates/README.md)

Constructors that can be returned : [`updatesTooLong`](../../constructor/updatesTooLong/README.md) , [`updateShortMessage`](../../constructor/updateShortMessage/README.md) , [`updateShortChatMessage`](../../constructor/updateShortChatMessage/README.md) , [`updateShort`](../../constructor/updateShort/README.md) , [`updatesCombined`](../../constructor/updatesCombined/README.md) , [`updates`](../../constructor/updates/README.md) , [`updateShortSentMessage`](../../constructor/updateShortSentMessage/README.md)

## Related

[`messages.clearAllDrafts`](../../method/messages.clearAllDrafts/README.md) , [`messages.saveDraft`](../../method/messages.saveDraft/README.md)

## Layer history

* [Layer 53](../../layer/53/README.md) : Added
