[Overview](../../README.md) / [Types](../../types.md) / [wallet](../../types.md#wallet) / StakingInfo

# wallet.StakingInfo

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/wallet.StakingInfo/](https://tl.liveproto.dev/type/wallet.StakingInfo/)
* Telegram docs : [core.telegram.org/type/wallet.StakingInfo](https://core.telegram.org/type/wallet.StakingInfo)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`walletStakingInfo`](../../constructor/walletStakingInfo/README.md) | `#d90a0d4a` |  |

## Signature

```tl
walletStakingInfo#d90a0d4a flags:# halted:flags.0?true deposits_closed:flags.1?true apr:double staked:long available:long pending_ton:long round_closes_at:int daily_profit:flags.2?long monthly_profit:flags.3?long earned_total:flags.4?long = wallet.StakingInfo;
```

## Used by

### Returned by 1

[`wallet.getStakingInfo`](../../method/wallet.getStakingInfo/README.md)

## Layer history

* [Layer 236](../../layer/236/README.md) : Added
