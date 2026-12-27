[Overview](../../README.md) / [Methods](../../methods.md) / [wallet](../../methods.md#wallet) / stake

# wallet.stake

```tl
wallet.stake#321d6b4f flags:# stake_all:flags.0?true amount:long = wallet.StakingPrepared;
```

* ID : `#321d6b4f`
* Schema : API , Layer 238
* Added : [Layer 236](../../layer/236/README.md)
* LiveProto TL : [tl.liveproto.dev/method/wallet.stake/](https://tl.liveproto.dev/method/wallet.stake/)
* Telegram docs : [core.telegram.org/method/wallet.stake](https://core.telegram.org/method/wallet.stake)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `stake_all` | `true` | Flag `flags.0` |  |
| `amount` | `long` | Required |  |

## Result

[`wallet.StakingPrepared`](../../type/wallet.StakingPrepared/README.md)

Constructors that can be returned : [`walletStakingPrepared`](../../constructor/walletStakingPrepared/README.md)

## Layer history

* [Layer 236](../../layer/236/README.md) : Added
