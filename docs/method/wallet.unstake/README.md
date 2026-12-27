[Overview](../../README.md) / [Methods](../../methods.md) / [wallet](../../methods.md#wallet) / unstake

# wallet.unstake

```tl
wallet.unstake#f46f432c flags:# withdraw_all:flags.0?true amount:long = wallet.StakingPrepared;
```

* ID : `#f46f432c`
* Schema : API , Layer 238
* Added : [Layer 236](../../layer/236/README.md)
* LiveProto TL : [tl.liveproto.dev/method/wallet.unstake/](https://tl.liveproto.dev/method/wallet.unstake/)
* Telegram docs : [core.telegram.org/method/wallet.unstake](https://core.telegram.org/method/wallet.unstake)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `withdraw_all` | `true` | Flag `flags.0` |  |
| `amount` | `long` | Required |  |

## Result

[`wallet.StakingPrepared`](../../type/wallet.StakingPrepared/README.md)

Constructors that can be returned : [`walletStakingPrepared`](../../constructor/walletStakingPrepared/README.md)

## Layer history

* [Layer 236](../../layer/236/README.md) : Added
