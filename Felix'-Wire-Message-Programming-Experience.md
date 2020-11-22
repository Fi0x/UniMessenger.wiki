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

### Implemented
#### Client ID
- When user profile is loaded, the getClientID method is called
- All clients are requested and the id of each one is saved in an array