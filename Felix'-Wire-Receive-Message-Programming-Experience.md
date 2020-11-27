- Used the last-notification response that kai got
- Need to use /notifications
- With the keys I got from the tests I only select notifications that are messages
- Decrypting all notifications gives an error: DuplicateMessage
  - Can't decrypt the same message twice
  - Need to use since to get only new notifications
- Added the ?client= specification to the url to only get notifications for the own client
- Stored the time of the notification in a timestamp and compared it with the timestamp of the last notification
  - Notification is old -> ignore
  - Notification is new -> decrypt
- Message doesn't get stored currently

## Tests
### Finding out what can be in the payload of a notification
#### Keys and in which payload types they occur:
- Type
  - always
- Client
  - _user.client-add_
  - _user.client-remove_
- Data
  - _conversation.otr-message-add_
  - _conversation.member-join_
  - _conversation.create_
- From
  - _conversation.otr-message-add_
  - _conversation.member-join_
  - _conversation.create_
- Time
  - _onversation.otr-message-add_
  - _conversation.member-join_
  - _conversation.create_
- Conversation
  - _conversation.otr-message-add_
  - _conversation.member-join_
  - _conversation.create_
- Connection
  - _user.connection_
- User
  - _user.connection_
  - _user.activate_
- Value
  - _user.properties-set_
- Key
  - _user.properties-set_

#### Important payloads
- user.connection
  - contains name of conversation-partner
  - Only for contact requests
- user.properties-set
  - has something to do with calls
- conversation.otr-message-add
  - Normal message

### Find out how to use ?since= in notification requests