# Goal
**Finding out how to send Wire messages correctly**

# Procedure
## Analysis of the Wire API
### Getting information from [this website](https://staging-nginz-https.zinfra.io/swagger-ui/)
#### Useful commands
- GET /self
- PUT /self
- GET /self/name
- POST /users/handles
- POST /users/prekeys: Given a map of user IDs to client IDs return a prekey for each one.
  - Might help to connect to another user
- GET /connections: Lists the connections to other users
- GET /clients: Get a list of all registered clients
  - Might help to find the own client id

### Testing in Java

## Results
### Website
**Each user has 1 userID, but has a clientID for each device**
#### GET /self
- Response codes
  - 200: Get your profile
  - 401: Authorization required
- Response body (json)
  - email (optional)
  - phone (optional)
  - handle (optional)
  - locale (**required**)
  - managed_by (optional)
  - accent_id (optional)
  - name (**required**)
  - id (**required**)
  - deleted (optional)
  - assets (**required**)
    - Asset
      - size (**required**)
      - key (**required**)
      - type (**required**)

#### PUT /self
- Responses
  - 200: Profile updated
  - 401: Authorization required
- Requires a json body
- Responds a html body

#### GET /self/name
- Responses
  - 200: Get your profile
  - 401: Authorization required
- Returns json body with username

#### POST /users/handles
- Responses
  - 200: Get your profile
  - 401: Authorization required
- Requires json body
  - return (optional): number of free handles
  - handles (**required**): list of handles to check
- Returns a html body

### Tests in Java
#### GET /self
- Using a HTTP request without bearer token results in a 401 response code
- Using the bearer token in the url reslults in a 200 response code
- No special header
- Body is a json format
  - email: String
  - handle: String
  - locale: locale
  - managed_by: "wire"
  - accent_id: int
  - picture: "[]"
  - name: String
  - id: Hex
  - asets: Array
    - ""
      - size: "preview"
      - key: Hex
      - type: "image"
    - ""
      - size: "complete"
      - key: Hex
      - type: "image"
- Storing information in WireStorage class
- Comparing IDs
  - User ID from login and the one from this response are the same