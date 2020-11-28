# Message sending
## Ideas
#### Helpful requests
- GET /await: Creates a websocket connection
  - Might be useful to receive new messages
- GET /notifications: Fetch notifications
  - Might be useful to receive new messages

## Programmed
### Required data
#### Client ID
- Client IDs can be obtained by using the GET /clients request, which returns a list of all clients
- The GET /clients/{client} request returns information about a single client. This contains a cookie associated with the client
- The cookie can be compared with the stored cookie
- The POST /clients request can be used to register a new client that is not in the client list
  - A valid pre-key needs to be provided

### Implemented
#### Client ID
- When user profile is loaded, the getClientID method is called
- All clients are requested and the id of each one is saved in an array
- For each client id the /clients/{client} operation is requested
- Added the registerClient method to add a new client
  - Used a prekey from another user as lastkey to test it.
  - Generated prekeys for other prekeys.
- Only the cookie for the own client is returned in the response of /clients/{client}

#### Send message
- Using the client ID I got from the previous experiment
- Having Problems with the recipients because using user ID instead of clientID
- Using /users/{uid}/clients to get all client IDs of a user
  - Clients of own user are also required
- With all clients added response code is 201
- Removed own client as recipient to fix a small warning
- Added multi-line-support for user input

#### Encrypt messages
- Added a method to get the prekeys of all receiving clients
- Prekeys can be used in a method from kai to make OTR Content out of a message

# Message receiving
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

# Message encryption
- Sending an unencrypted message results in a 999 error on the recipients end
- Using the Cryptobox to encrypt the messages to send
- Sending an encrypted message results in a 204 error on the recipients end
  - Device ID of the sender changed
  - Maybe we store the wrong client ID?
- Need to implement the function to remove all clients of an account
- Encountered the problem that the java HttpClient doesn't support DELETE
- Deleted clients manually
- Sending a message now has the following outcome
  - Result: success
  - Web-Client: displays correct message
  - Web-Client Felix: displays correct message
  - Web-Client Kai: displays correct message
  - Phone Kai: Still crash
  - Phone Felix: doesn't receive messages since a few days