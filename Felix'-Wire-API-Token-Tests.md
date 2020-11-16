# Goal
**Finding out how to get the right access token from Wire**

# Procedure
## Analysis of the Wire API
#### Reading [this](https://docs.wire.com/understand/api-client-perspective/authentication.html) documentation

#### Testing in Java with Test account
- Using my test account
- Creating POST login requests
- Printing response header and body in console

## Results
#### Website
- Bearer tokens
  - Valid for 15 minutes
  - Used for all functions
- User tokens (Persistent cookies? -kai)
  - Valid for a few months
  - Only usable to get new bearer tokens

#### Tests in Java
- Header
  - access-control-allow-credentials
  - access-control-expose-headers
  - connection
  - content-length
  - content-type
  - date
    - might be useful to combine with valid time
  - request-id
  - server
  - set-cookie
    - cookie ID
    - Path=/access
    - HttpOnly
    - Secure
  - strict-transport-security
    - max-age=31536000
    - includeSubDomains
    - preload
  - vary
    - Accept-Encoding
- Body
  - Bearer token
  - User ID
  - Valid time