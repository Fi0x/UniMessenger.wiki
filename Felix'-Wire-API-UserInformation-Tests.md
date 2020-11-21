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

### Testing in Java

## Results
### Website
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