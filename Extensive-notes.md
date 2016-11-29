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

For an example:
```sql
SELECT _id, unique_row_id, body, type, thread_id, address, address_device_id, subject, date_sent, date_received, m_type, msg_box, status, part_count, ct_l, tr_id, m_size, exp, st, delivery_receipt_count, mismatched_identities, network_failures, subscription_id, expires_in, expire_started, transport_type, attachment_id, unique_id, mid, data_size, _data, ct, cl, cd, name, pending_push 

FROM (
  SELECT DISTINCT date_sent AS date_sent, date AS date_received, _id, 'SMS::' || _id || '::' || date_sent AS unique_row_id, NULL AS attachment_id, body, read, thread_id, type, address, address_device_id, subject, NULL AS m_type, NULL AS msg_box, status, NULL AS part_count, NULL AS ct_l, NULL AS tr_id, NULL AS m_size, NULL AS exp, NULL AS st, delivery_receipt_count, mismatched_identities, subscription_id, expires_in, expire_started, NULL AS network_failures, 'sms' AS transport_type, NULL AS unique_id, NULL AS mid, NULL AS data_size, NULL AS _data, NULL AS ct, NULL AS cl, NULL AS cd, NULL AS name, NULL AS pending_push 
  
  FROM sms 
  
  WHERE (thread_id = 1) 
  
  UNION ALL 
  
  SELECT DISTINCT date AS date_sent, date_received AS date_received, mms._id AS _id, 'MMS::' || mms._id || '::' || date AS unique_row_id, part._id AS attachment_id, body, read, thread_id, NULL AS type, address, address_device_id, NULL AS subject, m_type, msg_box, NULL AS status, part_count, ct_l, tr_id, m_size, exp, st, delivery_receipt_count, mismatched_identities, subscription_id, expires_in, expire_started, network_failures, 'mms' AS transport_type, unique_id, NULL AS mid, data_size, NULL AS _data, ct, cl, cd, name, pending_push 
  
  FROM mms 
  
  LEFT OUTER JOIN part ON part._id = (

    SELECT part._id 
    
    FROM part WHERE part.mid = mms._id LIMIT 1
  )
  
  WHERE (thread_id = 1) 
  
  ORDER BY date_received DESC 
  LIMIT 1
)
```

* Conversation List Activity (onCreateConversation)
* Conversation Activity (onCreate)
* Conversation Fragment (onCreateLoader)
* Conversation Loader (getCursor)
* MmsSmsDatabase

## Conversation
The flow from clicking a conversation item:
```
11-26 15:57:10.706 4336-4336/org.thoughtcrime.securesms W/PassphraseRequiredActionBarActivity: onCreate(null)
11-26 15:57:10.710 4336-4336/org.thoughtcrime.securesms W/ExperienceUpgradeActivity: getExperienceUpgrade(211)
11-26 15:57:10.713 4336-4336/org.thoughtcrime.securesms W/PassphraseRequiredActionBarActivity: routeApplicationState(), state: 0
11-26 15:57:10.720 4336-4336/org.thoughtcrime.securesms W/PassphraseRequiredActionBarActivity: initializeClearKeyReceiver()
11-26 15:57:10.721 4336-4336/org.thoughtcrime.securesms W/ConversationActivity: onCreate()
11-26 15:57:10.883 4336-4336/org.thoughtcrime.securesms W/QuickAttachmentDrawer: updateControlsView()
11-26 15:57:11.462 4336-4336/org.thoughtcrime.securesms I/ConversationFragment: onCreateLoader
11-26 15:57:11.463 4336-4387/org.thoughtcrime.securesms I/ConversationLoader: getCursor
11-26 15:57:11.464 4336-4387/org.thoughtcrime.securesms W/MmsSmsDatabase: Executing query: ...
...
11-26 15:57:11.478 4336-4336/org.thoughtcrime.securesms W/PassphraseRequiredActionBarActivity: onResume()
11-26 15:57:11.543 4336-8676/org.thoughtcrime.securesms W/MmsSmsDatabase: Executing query: ...
...
11-26 15:57:11.654 4336-4336/org.thoughtcrime.securesms W/MessageRetrievalService: Active Count: 1
```
1. `ConversationListFragment.onItemClick`, `handleCreateConversation`
2. `ConversationSelectedListener` (or its concrete class `ConversationListActivity`) `onCreateConversation`.
3. Intent for `ConversationActivity`
4. `ConversationFragment.onCreateLoader`

## Master Secret
* `MasterSecret` is obtained in `PassphraseRequiredActionBarActivity`.  The subclass of this activity, `ConversationListActivity`, is the app entry point.
* `MasterSecret` is created in `PassphraseCreateActivity.doInBackground`.  The `passphrase` is used as the argument for `MasterSecretUtil.generateMasterSecret`.

The `MasterSecret` has the following components:
- encryption secret: AES generated secret key
- MAC secret: HmacSHA1 generated secret key
- passphrase: string input from the user
- Randomization: 
  - encryption salt: SHA1PRNG random key
  - MAC salt: SHA1PRNG random key
  - passphrase iterations: function of the elapse time of `SecretKeyFactory.generateSecret` and passphrase

The `MasterSecret` is only a pair of the encryption secret and the MAC secret.  The other components are saved to the `context`, in particular:
- encryption salt
- MAC salt
- passphrase iterations
- `master_secret`: combination of all the components

Note that the `MasterSecret` is different from the `context`'s `master_secret`, where the former is independent of the passphrase.

When a user first initializes Signal, a few secrets are generated:

1. A 128-bit symmetric encryption key
2. A 160-bit symmetric MAC key
3. An Elliptic curve cryptographic (ECC) keypair

The `MasterSecret` includes 1 and 2.

# Asymmetric encryption
`AsymmetricMasterCipher` is used to asymmetricly encrypt local data.  This is used in the case where TextSecure receives an SMS, but the user's local encryption passphrase is not cached (either because of a timeout, or because it hasn't yet been entered). 

In this case, we have access to the public key of a local keypair.  We encrypt the message with this, and put it into the DB.  When the user enters their passphrase, we can get access to the private key of the local keypair, decrypt the message, and replace it into the DB with symmetric encryption. 

The encryption protocol is as follows:

1. Generate an ephemeral keypair.
2. Do ECDH with the public key of the local durable keypair.
3. Do KMF with the ECDH result to obtain a master secret.
4. Encrypt the message with that master secret.

The code path that does step 4 is in`MasterSecretDecryptJob.onRun`:

- `EncryptingSmsDatabase.getDecryptingInProgressMessages`
- `MasterSecretDecryptJob.getAsymmetricDecryptedBody`
- `EncryptingSmsDatabase.updateMessageBody`

# Resource
[Emulator Documentation](https://developer.android.com/studio/run/emulator.html)