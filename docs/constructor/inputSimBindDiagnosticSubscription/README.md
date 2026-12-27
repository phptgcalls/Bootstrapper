[Overview](../../README.md) / [Constructors](../../constructors.md) / [global](../../constructors.md#global) / inputSimBindDiagnosticSubscription

# inputSimBindDiagnosticSubscription

```tl
inputSimBindDiagnosticSubscription#24ece61c flags:# subscription_id:int slot_index:flags.0?int sim_state:flags.1?int home_mcc_mnc:flags.2?string = InputSimBindDiagnosticSubscription;
```

* ID : `#24ece61c`
* Schema : API , Layer 238
* Added : [Layer 237](../../layer/237/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/inputSimBindDiagnosticSubscription/](https://tl.liveproto.dev/constructor/inputSimBindDiagnosticSubscription/)
* Telegram docs : [core.telegram.org/constructor/inputSimBindDiagnosticSubscription](https://core.telegram.org/constructor/inputSimBindDiagnosticSubscription)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `subscription_id` | `int` | Required |  |
| `slot_index` | `int` | Optional `flags.0` |  |
| `sim_state` | `int` | Optional `flags.1` |  |
| `home_mcc_mnc` | `string` | Optional `flags.2` |  |

## Type

[`InputSimBindDiagnosticSubscription`](../../type/InputSimBindDiagnosticSubscription/README.md)

## Related

[`inputSimBindDiagnosticEvent`](../../constructor/inputSimBindDiagnosticEvent/README.md) , [`inputSimInfo`](../../constructor/inputSimInfo/README.md) , [`updateSimBindState`](../../constructor/updateSimBindState/README.md) , [`inputInvoiceChatInviteSubscription`](../../constructor/inputInvoiceChatInviteSubscription/README.md) , [`inputStorePaymentPremiumSubscription`](../../constructor/inputStorePaymentPremiumSubscription/README.md) , [`inputChannel`](../../constructor/inputChannel/README.md) , [`inputDocument`](../../constructor/inputDocument/README.md) , [`inputFile`](../../constructor/inputFile/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Added
