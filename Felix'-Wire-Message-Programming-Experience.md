## Ideas
#### Helpful requests
- GET /await: Creates a websocket connection
  - Might be useful to receive new messages
- GET /notifications: Fetch notifications
  - Might be useful to receive new messages
- POST /users/prekeys: Given a map of user IDs to client IDs return a prekey for each one.
  - Might help to connect to another user
- GET /connections: Lists the connections to other users
  - Might help to send messages
- GET **/clients:** Get a list of all registered clients
  - Might help to find the own client id

## Programmed
#### Tests: **_userID != clientID_**
- Sent /clients GET request to receive all clientIDs
- Used a clientID from the as sender in the //conversations/otr/messages POST request
  - Response is still 400
  - no more invalid clientID error for sender
  - new Error: UUID.fromText failed for recipients
    - need to add valid recipients