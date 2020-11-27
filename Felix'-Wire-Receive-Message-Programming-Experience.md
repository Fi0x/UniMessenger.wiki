- Used the last-notification response that kai got
- Need to use /notifications
- With the keys I got from the tests I only select notifications that are messages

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