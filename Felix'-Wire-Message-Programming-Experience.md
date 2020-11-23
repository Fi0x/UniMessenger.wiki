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
- The GET /clients/{client} request returns information about a single client. _This contains a cookie associated with the client_
- _The cookie can be compared with the stored cookie_ **The cookie is not returned! At least not for other clients**
- The POST /clients request can be used to register a new client that is not in the client list

### Implemented
#### Client ID
- When user profile is loaded, the getClientID method is called
- All clients are requested and the id of each one is saved in an array
- For each client id the /clients/{client} operation is requested
- Added the registerClient method to add a new client