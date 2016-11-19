## Emulator
Have to use my own number.

### Default phone number
The default phone number can be found in Settings -> Phone status -> Status -> SIM Status.

### Send SMS
Command + Shift + P.

## Address and Number and Recipient and Contact
* These fields seems interchangeable.  The table `sms` stores `Address`, which is a string of comma-delimited list of `Number` (See `RecipientFactory#getRecipientIdFromNumber`).  `Number` is just a phone number.  The recipient(s) can be be looked up from phone numbers from `RecipientFactory#getRecipientIdFromNumber`. 

* The contacts can be searched by keywords from the conversation list. The search phrase is used to query the `ContentResolver`, which seems to filter based on contact names.  The search cursor looks up corresponding phone numbers (See `ContactAccessor#getNumbersForThreadSearchFilter`).  These phone numbers are then used to search for conversations/threads in the `thread` table (See `ThreadDatabase#getFilteredConversationList`).  

* The `thread` table has `Recipient IDs` attribute, which stores one recipient id (not a list) for one row / thread.  Note that the recipient id is a `long`, which is different from address, which is a `string`.  
The phone numbers can be translated to recipient ids by `CanonicalAddressDatabase#getCanonicalAddressIds`. The Recipient IDs are also called `CanonicalAddressIds`.  

* It seems a phone number is equivalent to an address.  A recipient id is equivalent to an address id.  There is also an address device id, which is something else.  The contact name is not stored anywhere in the Signal tables, but can be looked up from the content resolver, which is a URI resource on Android.

## Conversation and Conversation List
* A conversation corresponds to a thread.  (See `ConversationLoader`)  The query goes to `MmsSmsDatabase`, which is a union of `sms` and `mms` tables.
* A conversation list 

# Resource
[Emulator Documentation](https://developer.android.com/studio/run/emulator.html)