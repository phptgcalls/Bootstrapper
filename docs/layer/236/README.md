[Overview](../../README.md) / [Layers](../../layers.md) / Layer 236

# Layer 236

Compared with layer 235

* Date : 2026-12-03
* Source : [telegramdesktop/tdesktop](https://raw.githubusercontent.com/telegramdesktop/tdesktop/69d6e8cecd1ce6f8c8064e7805009fdf9c8bbd03/Telegram/SourceFiles/mtproto/scheme/api.tl)
* Files : `api.tl` , `mtproto.tl`
* Previous : [Layer 235](../../layer/235/README.md)
* Next : [Layer 237](../../layer/237/README.md)
* LiveProto TL : [tl.liveproto.dev/layer/236/](https://tl.liveproto.dev/layer/236/)

## Methods `+4`

### Added 4

```diff
+ feed.getSponsoredMessages#87af16d4 flags:# for_you:flags.0?true = messages.SponsoredMessages;
+ wallet.getStakingInfo#a75d90fb = wallet.StakingInfo;
+ wallet.stake#321d6b4f flags:# stake_all:flags.0?true amount:long = wallet.StakingPrepared;
+ wallet.unstake#f46f432c flags:# withdraw_all:flags.0?true amount:long = wallet.StakingPrepared;
```

[`feed.getSponsoredMessages`](../../method/feed.getSponsoredMessages/README.md) , [`wallet.getStakingInfo`](../../method/wallet.getStakingInfo/README.md) , [`wallet.stake`](../../method/wallet.stake/README.md) , [`wallet.unstake`](../../method/wallet.unstake/README.md)

## Constructors `+6 ~1`

### Added 6

```diff
+ walletStakingActionDeposit#55b9ed3b = WalletStakingAction;
+ walletStakingActionWithdraw#f18bd73 = WalletStakingAction;
+ walletStakingActionWithdrawPending#34e46ca8 = WalletStakingAction;
+ walletStakingInfo#77f36bf3 flags:# halted:flags.0?true deposits_closed:flags.1?true apr:double staked:long available:long pending_ton:long round_closes_at:int = wallet.StakingInfo;
+ walletStakingPrepared#3ea23faf destination:string value:long body:bytes = wallet.StakingPrepared;
+ walletTransactionPeerStaking#9f7783f7 action:WalletStakingAction = WalletTransactionPeer;
```

[`walletStakingActionDeposit`](../../constructor/walletStakingActionDeposit/README.md) , [`walletStakingActionWithdraw`](../../constructor/walletStakingActionWithdraw/README.md) , [`walletStakingActionWithdrawPending`](../../constructor/walletStakingActionWithdrawPending/README.md) , [`walletStakingInfo`](../../constructor/walletStakingInfo/README.md) , [`walletStakingPrepared`](../../constructor/walletStakingPrepared/README.md) , [`walletTransactionPeerStaking`](../../constructor/walletTransactionPeerStaking/README.md)

### Changed 1

```diff
- messages.sponsoredMessages#ffda656d flags:# posts_between:flags.0?int start_delay:flags.1?int between_delay:flags.2?int messages:Vector<SponsoredMessage> chats:Vector<Chat> users:Vector<User> = messages.SponsoredMessages;
+ messages.sponsoredMessages#9aa4ce9f flags:# posts_between:flags.0?int start_delay:flags.1?int between_delay:flags.2?int first_after_posts:flags.3?int messages:Vector<SponsoredMessage> chats:Vector<Chat> users:Vector<User> = messages.SponsoredMessages;
```

[`messages.sponsoredMessages`](../../constructor/messages.sponsoredMessages/README.md)

## Types `+3`

### Added 3

[`wallet.StakingInfo`](../../type/wallet.StakingInfo/README.md) , [`wallet.StakingPrepared`](../../type/wallet.StakingPrepared/README.md) , [`WalletStakingAction`](../../type/WalletStakingAction/README.md)
