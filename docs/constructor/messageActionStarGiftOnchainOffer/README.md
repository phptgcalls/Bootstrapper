[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / messageActionStarGiftOnchainOffer

# messageActionStarGiftOnchainOffer

```tl
messageActionStarGiftOnchainOffer#444a6568 flags:# accepted:flags.0?true declined:flags.1?true cancelled:flags.2?true expired:flags.3?true settled:flags.6?true buyer:flags.7?true cancelling:flags.8?true offer_id:long gift:StarGift amount:long fee_bps:int expires_at:int offer_address:string buyer_refund:flags.4?long fine:flags.5?long = MessageAction;
```

* ID : `#444a6568`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/messageActionStarGiftOnchainOffer/](https://tl.liveproto.dev/constructor/messageActionStarGiftOnchainOffer/)
* Telegram docs : [core.telegram.org/constructor/messageActionStarGiftOnchainOffer](https://core.telegram.org/constructor/messageActionStarGiftOnchainOffer)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `accepted` | `true` | Flag `flags.0` |  |
| `declined` | `true` | Flag `flags.1` |  |
| `cancelled` | `true` | Flag `flags.2` |  |
| `expired` | `true` | Flag `flags.3` |  |
| `settled` | `true` | Flag `flags.6` |  |
| `buyer` | `true` | Flag `flags.7` |  |
| `cancelling` | `true` | Flag `flags.8` |  |
| `offer_id` | `long` | Required |  |
| `gift` | [`StarGift`](../../type/StarGift/README.md) | Required |  |
| `amount` | `long` | Required |  |
| `fee_bps` | `int` | Required |  |
| `expires_at` | `int` | Required |  |
| `offer_address` | `string` | Required |  |
| `buyer_refund` | `long` | Optional `flags.4` |  |
| `fine` | `long` | Optional `flags.5` |  |

## Type

[`MessageAction`](../../type/MessageAction/README.md)

Other constructors of this type : [`messageActionEmpty`](../../constructor/messageActionEmpty/README.md) , [`messageActionChatCreate`](../../constructor/messageActionChatCreate/README.md) , [`messageActionChatEditTitle`](../../constructor/messageActionChatEditTitle/README.md) , [`messageActionChatEditPhoto`](../../constructor/messageActionChatEditPhoto/README.md) , [`messageActionChatDeletePhoto`](../../constructor/messageActionChatDeletePhoto/README.md) , [`messageActionChatAddUser`](../../constructor/messageActionChatAddUser/README.md) , [`messageActionChatDeleteUser`](../../constructor/messageActionChatDeleteUser/README.md) , [`messageActionChatJoinedByLink`](../../constructor/messageActionChatJoinedByLink/README.md) , [`messageActionChannelCreate`](../../constructor/messageActionChannelCreate/README.md) , [`messageActionChatMigrateTo`](../../constructor/messageActionChatMigrateTo/README.md) , [`messageActionChannelMigrateFrom`](../../constructor/messageActionChannelMigrateFrom/README.md) , [`messageActionPinMessage`](../../constructor/messageActionPinMessage/README.md) , [`messageActionHistoryClear`](../../constructor/messageActionHistoryClear/README.md) , [`messageActionGameScore`](../../constructor/messageActionGameScore/README.md) , [`messageActionPaymentSentMe`](../../constructor/messageActionPaymentSentMe/README.md) , [`messageActionPaymentSent`](../../constructor/messageActionPaymentSent/README.md) , [`messageActionPhoneCall`](../../constructor/messageActionPhoneCall/README.md) , [`messageActionScreenshotTaken`](../../constructor/messageActionScreenshotTaken/README.md) , [`messageActionCustomAction`](../../constructor/messageActionCustomAction/README.md) , [`messageActionBotAllowed`](../../constructor/messageActionBotAllowed/README.md) , [`messageActionSecureValuesSentMe`](../../constructor/messageActionSecureValuesSentMe/README.md) , [`messageActionSecureValuesSent`](../../constructor/messageActionSecureValuesSent/README.md) , [`messageActionContactSignUp`](../../constructor/messageActionContactSignUp/README.md) , [`messageActionGeoProximityReached`](../../constructor/messageActionGeoProximityReached/README.md) , [`messageActionGroupCall`](../../constructor/messageActionGroupCall/README.md) , [`messageActionInviteToGroupCall`](../../constructor/messageActionInviteToGroupCall/README.md) , [`messageActionSetMessagesTTL`](../../constructor/messageActionSetMessagesTTL/README.md) , [`messageActionGroupCallScheduled`](../../constructor/messageActionGroupCallScheduled/README.md) , [`messageActionSetChatTheme`](../../constructor/messageActionSetChatTheme/README.md) , [`messageActionChatJoinedByRequest`](../../constructor/messageActionChatJoinedByRequest/README.md) , [`messageActionWebViewDataSentMe`](../../constructor/messageActionWebViewDataSentMe/README.md) , [`messageActionWebViewDataSent`](../../constructor/messageActionWebViewDataSent/README.md) , [`messageActionGiftPremium`](../../constructor/messageActionGiftPremium/README.md) , [`messageActionTopicCreate`](../../constructor/messageActionTopicCreate/README.md) , [`messageActionTopicEdit`](../../constructor/messageActionTopicEdit/README.md) , [`messageActionSuggestProfilePhoto`](../../constructor/messageActionSuggestProfilePhoto/README.md) , [`messageActionRequestedPeer`](../../constructor/messageActionRequestedPeer/README.md) , [`messageActionSetChatWallPaper`](../../constructor/messageActionSetChatWallPaper/README.md) , [`messageActionGiftCode`](../../constructor/messageActionGiftCode/README.md) , [`messageActionGiveawayLaunch`](../../constructor/messageActionGiveawayLaunch/README.md) , [`messageActionGiveawayResults`](../../constructor/messageActionGiveawayResults/README.md) , [`messageActionBoostApply`](../../constructor/messageActionBoostApply/README.md) , [`messageActionRequestedPeerSentMe`](../../constructor/messageActionRequestedPeerSentMe/README.md) , [`messageActionPaymentRefunded`](../../constructor/messageActionPaymentRefunded/README.md) , [`messageActionGiftStars`](../../constructor/messageActionGiftStars/README.md) , [`messageActionPrizeStars`](../../constructor/messageActionPrizeStars/README.md) , [`messageActionStarGift`](../../constructor/messageActionStarGift/README.md) , [`messageActionStarGiftUnique`](../../constructor/messageActionStarGiftUnique/README.md) , [`messageActionPaidMessagesRefunded`](../../constructor/messageActionPaidMessagesRefunded/README.md) , [`messageActionPaidMessagesPrice`](../../constructor/messageActionPaidMessagesPrice/README.md) , [`messageActionConferenceCall`](../../constructor/messageActionConferenceCall/README.md) , [`messageActionTodoCompletions`](../../constructor/messageActionTodoCompletions/README.md) , [`messageActionTodoAppendTasks`](../../constructor/messageActionTodoAppendTasks/README.md) , [`messageActionSuggestedPostApproval`](../../constructor/messageActionSuggestedPostApproval/README.md) , [`messageActionSuggestedPostSuccess`](../../constructor/messageActionSuggestedPostSuccess/README.md) , [`messageActionSuggestedPostRefund`](../../constructor/messageActionSuggestedPostRefund/README.md) , [`messageActionGiftTon`](../../constructor/messageActionGiftTon/README.md) , [`messageActionSuggestBirthday`](../../constructor/messageActionSuggestBirthday/README.md) , [`messageActionStarGiftPurchaseOffer`](../../constructor/messageActionStarGiftPurchaseOffer/README.md) , [`messageActionStarGiftPurchaseOfferDeclined`](../../constructor/messageActionStarGiftPurchaseOfferDeclined/README.md) , [`messageActionNewCreatorPending`](../../constructor/messageActionNewCreatorPending/README.md) , [`messageActionChangeCreator`](../../constructor/messageActionChangeCreator/README.md) , [`messageActionNoForwardsToggle`](../../constructor/messageActionNoForwardsToggle/README.md) , [`messageActionNoForwardsRequest`](../../constructor/messageActionNoForwardsRequest/README.md) , [`messageActionPollAppendAnswer`](../../constructor/messageActionPollAppendAnswer/README.md) , [`messageActionPollDeleteAnswer`](../../constructor/messageActionPollDeleteAnswer/README.md) , [`messageActionManagedBotCreated`](../../constructor/messageActionManagedBotCreated/README.md) , [`messageActionChangeCommunity`](../../constructor/messageActionChangeCommunity/README.md) , [`messageActionChatJoinedViaCommunity`](../../constructor/messageActionChatJoinedViaCommunity/README.md) , [`messageActionGramTransfer`](../../constructor/messageActionGramTransfer/README.md) , [`messageActionWalletTonConnectRequest`](../../constructor/messageActionWalletTonConnectRequest/README.md) , [`messageActionNoPaidMessagesTokenUsed`](../../constructor/messageActionNoPaidMessagesTokenUsed/README.md) , [`messageActionBotInvite`](../../constructor/messageActionBotInvite/README.md)

## Related

[`messageActionStarGiftPurchaseOffer`](../../constructor/messageActionStarGiftPurchaseOffer/README.md) , [`messageActionStarGiftPurchaseOfferDeclined`](../../constructor/messageActionStarGiftPurchaseOfferDeclined/README.md) , [`messageActionGiftStars`](../../constructor/messageActionGiftStars/README.md) , [`messageActionStarGift`](../../constructor/messageActionStarGift/README.md) , [`messageActionStarGiftUnique`](../../constructor/messageActionStarGiftUnique/README.md) , [`walletOnchainGiftActionOfferAccept`](../../constructor/walletOnchainGiftActionOfferAccept/README.md) , [`walletOnchainGiftActionOfferCancel`](../../constructor/walletOnchainGiftActionOfferCancel/README.md) , [`walletOnchainGiftActionOfferCreate`](../../constructor/walletOnchainGiftActionOfferCreate/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
