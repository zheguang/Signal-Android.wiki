# Branch
[cs295](https://github.com/zheguang/Signal-Android/tree/cs295)

# EDB search:
Signal supports search based on contacts.  We can expand this search based on message body, given that the messages are stored in EDB.  This way we can build upon the existing search UI.

## Current functionality
1. The UI starts in `ConversationListActivity`.
2. The activity initializes search within `initializeSearch`, which sets a callback for query submission on `ConversationListFragment`.  This callback passes the search query string as a filter to `ConversationListFragment.queryFilter`.
3. The `ConversationListFragment` is re-created / re-loaded once the `queryFilter` is set to display the filtered conversations.  The reload is through `ConversationListLoader` (in `ConversationListFragment.onCreateLoader`), which uses the `queryFilter` as the `filter`.
4. The `ConversationListLoader` creates a cursor on the database to perform search based on the filter.  Currently it supports only search based on contacts.
5. The `ConversationListLoader` returns a cursor of a list of conversations, filtered by phone numbers indicated by the filter.  First, it retrieves the phone numbers that contains the searched words in the filter from the Android contacts (`ContactAccessor#getNumbersForThreadSearchFilter`). Then it uses these phone numbers to retrieve threads from `thread` table.

When clicking a conversation from the conversation list:

1. This is during setup time: `ConversationListAdapter.onCreateItemViewHolder` sets a on-click callback for `ConversationListItem`.
2. `ConversationListFragment.onItemClick` gets called. 
3. `ConversationListActivity.onCreateConversation`
4. `ConversationActivity`


## TODO (done)
Expand the search based on message body.

1. (done) filter conversation list by searched keyword
2. (done) filter conversation list by searched keyword
2. (done) filter messages within a conversation by searched keyword

# EDB setup
The main issue with EDB setup is that it needs to build a multi-map for messages.  After installing Signal, the `sms` table is empty.  The only way to add tuples to the table is through receiving new text messages or importing from an existing SMS app.

## EDB setup from existing Signal SMS
This is easiest to test on an Android Emulator.  We assume there are existing SMS in Signal (either from importing form another SMS app or from receiving SMS to Signal).  We provide a button in the `Export` tab to set up an EDB on the *existing* Signal SMS.  To handle new incoming SMS after the EDB setup, please refer to [EDB update](#edb-update).

### TODO (done)
1. (done) Add a button to `ExportFragment` view about "Set up EDB". 
2. (done) Add handler for EDBSetup.
3. (done) Create cursor to read each messages from the EDB and create a multi-map of each word in a given message body to the message id.
4. (done, baring persistent storage for EDB) Create LEX2lev.  Find a place to store this instance.
5. Use LEX2lev instance to do search.  See [EDB Search](#edb-search).

## EDB setup from existing SMS app (not supported)
Signal supports importing from a pre-existing SMS app.  We can simply redirect the data into a LEX2lev EDB.  

### Current functionality
1. The UI starts at `ImportExportActivity`.
2. This activity has two tabs, one for import and one for export.  The implementation of each tab is a corresponding fragment. 
3. The `ImportFragment` creates the view of a list of options.  One of which is for importing SMS.  The implementation is a `DatabaseMigrationActivity` followed by a `ConversationListActivity`.  The latter is a view redirection, started when the former is completed. 
4. The `DatabaseMigrationActivity` has an `importButton`, which creates an intent of `ApplicationMigrationService`.  It gets an extra of `master_secret`.
5. The `ApplicationMigrationService` uses `SmsMigrator.migrateDatabase` to do the work.  For each conversation, the insertion to the sms-db happens in `SmsMigrator.migrateConversation`.
6. The message bodies of the migrated messages seem to be encrypted.  The encryption appears to be in `SmsMigrator.migrateConversation`. It calls `SmsMigrator.getContentValuesForRow`, which in turns calls `addEncryptedStringToStatement` with the `masterSecret` and the message body.

### TODO
1. Upon insertion into the database, create a multi-map of words in message body to message id. (The message id is stored as the primary key `_id` of the `sms` table. It seems to be implicitly set by the cursor either before or after the insert statement execution.  Either way we can get it from the cursor by `cursor.getColumnIndexOrThrow(SmsDatabse.ID)`.
2. After all the messages were inserted, the multi-map is used to create a LEX2lev EDB.
3. The first step is to store the LEX2lev EDB as a data member to the `EncryptedSmsDatabase`.  This may not be ideal as it is unclear when the `EncryptedSmsDatabase` would be reset.  We can experiment with the following storage options:
* `SharedPreferences`
* A file in the internal storage
* A row in a SQLite database table (one-row table called 'edb').
All this option entails serializing the LEX2lev EDB.

# EDB update
We need to use RH2lev as the construction in `Edb`.