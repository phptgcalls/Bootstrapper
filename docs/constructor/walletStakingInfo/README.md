[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / walletStakingInfo

# walletStakingInfo

```tl
walletStakingInfo#d90a0d4a flags:# halted:flags.0?true deposits_closed:flags.1?true apr:double staked:long available:long pending_ton:long round_closes_at:int daily_profit:flags.2?long monthly_profit:flags.3?long earned_total:flags.4?long = wallet.StakingInfo;
```

* ID : `#d90a0d4a`
* Schema : API , Layer 238
* Added : [Layer 236](../../layer/236/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/walletStakingInfo/](https://tl.liveproto.dev/constructor/walletStakingInfo/)
* Telegram docs : [core.telegram.org/constructor/walletStakingInfo](https://core.telegram.org/constructor/walletStakingInfo)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `halted` | `true` | Flag `flags.0` |  |
| `deposits_closed` | `true` | Flag `flags.1` |  |
| `apr` | `double` | Required |  |
| `staked` | `long` | Required |  |
| `available` | `long` | Required |  |
| `pending_ton` | `long` | Required |  |
| `round_closes_at` | `int` | Required |  |
| `daily_profit` | `long` | Optional `flags.2` |  |
| `monthly_profit` | `long` | Optional `flags.3` |  |
| `earned_total` | `long` | Optional `flags.4` |  |

## Type

[`wallet.StakingInfo`](../../type/wallet.StakingInfo/README.md)

## Related

[`walletStakingPrepared`](../../constructor/walletStakingPrepared/README.md) , [`updateWalletGaslessInfo`](../../constructor/updateWalletGaslessInfo/README.md) , [`walletStakingActionDeposit`](../../constructor/walletStakingActionDeposit/README.md) , [`walletStakingActionWithdraw`](../../constructor/walletStakingActionWithdraw/README.md) , [`walletTransactionPeerStaking`](../../constructor/walletTransactionPeerStaking/README.md) , [`walletStakingActionWithdrawPending`](../../constructor/walletStakingActionWithdrawPending/README.md) , [`botInfo`](../../constructor/botInfo/README.md) , [`userWallet`](../../constructor/userWallet/README.md)

## Layer history

* [Layer 238](../../layer/238/README.md) : Changed
* [Layer 236](../../layer/236/README.md) : Added
