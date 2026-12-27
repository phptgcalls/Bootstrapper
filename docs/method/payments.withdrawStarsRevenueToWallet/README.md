[Overview](../../README.md) / [Methods](../../methods.md) / [payments](../../methods.md#payments) / withdrawStarsRevenueToWallet

# payments.withdrawStarsRevenueToWallet

```tl
payments.withdrawStarsRevenueToWallet#5717e709 flags:# ton:flags.0?true peer:InputPeer amount:flags.1?long tmp_password:bytes = Bool;
```

* ID : `#5717e709`
* Schema : API , Layer 238
* Added : [Layer 234](../../layer/234/README.md)
* LiveProto TL : [tl.liveproto.dev/method/payments.withdrawStarsRevenueToWallet/](https://tl.liveproto.dev/method/payments.withdrawStarsRevenueToWallet/)
* Telegram docs : [core.telegram.org/method/payments.withdrawStarsRevenueToWallet](https://core.telegram.org/method/payments.withdrawStarsRevenueToWallet)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `ton` | `true` | Flag `flags.0` |  |
| `peer` | [`InputPeer`](../../type/InputPeer/README.md) | Required |  |
| `amount` | `long` | Optional `flags.1` |  |
| `tmp_password` | `bytes` | Required |  |

## Result

[`Bool`](../../type/Bool/README.md)

Constructors that can be returned : [`boolFalse`](../../constructor/boolFalse/README.md) , [`boolTrue`](../../constructor/boolTrue/README.md)

## Related

[`payments.withdrawStarGift`](../../method/payments.withdrawStarGift/README.md) , [`payments.getStarsRevenueStats`](../../method/payments.getStarsRevenueStats/README.md) , [`payments.getStarsRevenueWithdrawalUrl`](../../method/payments.getStarsRevenueWithdrawalUrl/README.md) , [`payments.getStarsRevenueAdsAccountUrl`](../../method/payments.getStarsRevenueAdsAccountUrl/README.md) , [`payments.toggleStarGiftsPinnedToTop`](../../method/payments.toggleStarGiftsPinnedToTop/README.md) , [`payments.changeStarsSubscription`](../../method/payments.changeStarsSubscription/README.md) , [`payments.convertStarGift`](../../method/payments.convertStarGift/README.md) , [`payments.craftStarGift`](../../method/payments.craftStarGift/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
