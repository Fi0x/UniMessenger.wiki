- Used the last-notification response that kai got
- Need to use /notifications

### Tests
#### Finding out what can be in the payload of a notification
Keys and in which payload types they occur:
- Type
  - always
- Client
  - [x] user.client-add
  - [ ] user.client-remove
- Data
  - [ ] conversation.otr-message-add
  - [ ] conversation.member-join
  - [ ] conversation.create
- From
  - [ ] conversation.otr-message-add
  - [ ] conversation.member-join
  - [ ] conversation.create
- Time
  - [ ] conversation.otr-message-add
  - [ ] conversation.member-join
  - [ ] conversation.create
- Conversation
  - [ ] conversation.otr-message-add
  - [ ] conversation.member-join
  - [ ] conversation.create
- Connection
  - [ ] user.connection
- User
  - [ ] user.connection
  - [ ] user.activate
- Value
  - [ ] user.properties-set
- Key
  - [ ] user.properties-set