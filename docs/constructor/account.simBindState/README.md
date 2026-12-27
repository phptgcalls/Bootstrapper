[Overview](../../README.md) / [Constructors](../../constructors.md) / [account](../../constructors.md#account) / simBindState

# account.simBindState

```tl
account.simBindState#ea80490 flags:# bound:flags.0?true primary:flags.1?true weak:flags.2?true required:flags.4?true restricted:flags.5?true until_date:flags.3?int = account.SimBindState;
```

* ID : `#0ea80490`
* Schema : API , Layer 238
* Added : [Layer 237](../../layer/237/README.md)
* LiveProto TL : [tl.liveproto.dev/constructor/account.simBindState/](https://tl.liveproto.dev/constructor/account.simBindState/)
* Telegram docs : [core.telegram.org/constructor/account.simBindState](https://core.telegram.org/constructor/account.simBindState)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `flags` | `#` | Bit field |  |
| `bound` | `true` | Flag `flags.0` |  |
| `primary` | `true` | Flag `flags.1` |  |
| `weak` | `true` | Flag `flags.2` |  |
| `required` | `true` | Flag `flags.4` |  |
| `restricted` | `true` | Flag `flags.5` |  |
| `until_date` | `int` | Optional `flags.3` |  |

## Type

[`account.SimBindState`](../../type/account.SimBindState/README.md)

## Layer history

* [Layer 237](../../layer/237/README.md) : Added
