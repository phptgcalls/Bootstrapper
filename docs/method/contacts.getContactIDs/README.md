[Overview](../../README.md) / [Methods](../../methods.md) / [contacts](../../methods.md#contacts) / getContactIDs

# contacts.getContactIDs

Get the telegram IDs of all contacts. Returns an array of Telegram user IDs for all contacts (0 if a contact does not have an associated Telegram account or have hidden their account using privacy settings).

```tl
contacts.getContactIDs#7adc669d hash:long = Vector<int>;
```

* ID : `#7adc669d`
* Schema : API , Layer 238
* Added : [Layer 87](../../layer/87/README.md)
* Who can use the method : Accounts only
* LiveProto TL : [tl.liveproto.dev/method/contacts.getContactIDs/](https://tl.liveproto.dev/method/contacts.getContactIDs/)
* Telegram docs : [core.telegram.org/method/contacts.getContactIDs](https://core.telegram.org/method/contacts.getContactIDs)

## Parameters

| Name | Type | Presence | Description |
| --- | --- | --- | --- |
| `hash` | `long` | Required | Hash used for caching, for more info click here |

## Result

`Vector<int>`

## Related

[`contacts.getContacts`](../../method/contacts.getContacts/README.md) , [`contacts.acceptContact`](../../method/contacts.acceptContact/README.md) , [`contacts.addContact`](../../method/contacts.addContact/README.md) , [`contacts.deleteContacts`](../../method/contacts.deleteContacts/README.md) , [`contacts.importContacts`](../../method/contacts.importContacts/README.md) , [`contacts.exportContactToken`](../../method/contacts.exportContactToken/README.md) , [`contacts.importContactToken`](../../method/contacts.importContactToken/README.md) , [`contacts.updateContactNote`](../../method/contacts.updateContactNote/README.md)

## Layer history

* [Layer 133](../../layer/133/README.md) : Changed
* [Layer 87](../../layer/87/README.md) : Added
