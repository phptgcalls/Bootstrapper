[Overview](../../README.md) / [Types](../../types.md) / [global](../../types.md#global) / WalletOnchainGiftAction

# WalletOnchainGiftAction

* Schema : API
* LiveProto TL : [tl.liveproto.dev/type/WalletOnchainGiftAction/](https://tl.liveproto.dev/type/WalletOnchainGiftAction/)
* Telegram docs : [core.telegram.org/type/WalletOnchainGiftAction](https://core.telegram.org/type/WalletOnchainGiftAction)

## Constructors

| Constructor | ID | Description |
| --- | --- | --- |
| [`walletOnchainGiftActionBuy`](../../constructor/walletOnchainGiftActionBuy/README.md) | `#f932b52d` |  |
| [`walletOnchainGiftActionDelist`](../../constructor/walletOnchainGiftActionDelist/README.md) | `#9a082f8e` |  |
| [`walletOnchainGiftActionChangePrice`](../../constructor/walletOnchainGiftActionChangePrice/README.md) | `#480a59bd` |  |
| [`walletOnchainGiftActionOfferCreate`](../../constructor/walletOnchainGiftActionOfferCreate/README.md) | `#e50fd20e` |  |
| [`walletOnchainGiftActionOfferAccept`](../../constructor/walletOnchainGiftActionOfferAccept/README.md) | `#f4d60e48` |  |
| [`walletOnchainGiftActionOfferCancel`](../../constructor/walletOnchainGiftActionOfferCancel/README.md) | `#65c8b78d` |  |
| [`walletOnchainGiftActionOfferDecline`](../../constructor/walletOnchainGiftActionOfferDecline/README.md) | `#c5a854ec` |  |
| [`walletOnchainGiftActionOfferExpire`](../../constructor/walletOnchainGiftActionOfferExpire/README.md) | `#da858ed0` |  |

## Signature

```tl
walletOnchainGiftActionBuy#f932b52d = WalletOnchainGiftAction;
walletOnchainGiftActionDelist#9a082f8e = WalletOnchainGiftAction;
walletOnchainGiftActionChangePrice#480a59bd flags:# old_price:flags.0?long new_price:long = WalletOnchainGiftAction;
walletOnchainGiftActionOfferCreate#e50fd20e flags:# offer_address:string counterparty_address:flags.0?string price:long amount:long service_fee:long expires_at:flags.1?int = WalletOnchainGiftAction;
walletOnchainGiftActionOfferAccept#f4d60e48 flags:# buyer:flags.0?true offer_address:string counterparty_address:string price:long service_fee:long = WalletOnchainGiftAction;
walletOnchainGiftActionOfferCancel#65c8b78d flags:# offer_address:string counterparty_address:flags.0?string price:flags.1?long refund_amount:long fine:flags.2?long = WalletOnchainGiftAction;
walletOnchainGiftActionOfferDecline#c5a854ec flags:# offer_address:string counterparty_address:flags.0?string price:flags.1?long refund_amount:long = WalletOnchainGiftAction;
walletOnchainGiftActionOfferExpire#da858ed0 flags:# offer_address:string counterparty_address:flags.0?string price:flags.1?long refund_amount:long = WalletOnchainGiftAction;
```

## Used by

### Contained in 1

[`walletTransactionPeerOnchainGift`](../../constructor/walletTransactionPeerOnchainGift/README.md)

## Layer history

* [Layer 234](../../layer/234/README.md) : Added
