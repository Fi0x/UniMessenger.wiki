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