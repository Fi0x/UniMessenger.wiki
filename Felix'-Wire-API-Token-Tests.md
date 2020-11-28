# Goal
**Finding out how to get the right access token from Wire**

# Procedure
## Analysis of the Wire API
#### Reading [this](https://docs.wire.com/understand/api-client-perspective/authentication.html) documentation

#### Testing in Java with Test account
- Using my test account to send POST login requests
- Printing response header and body in console to see if I built the request correctly and what usable information is returned

## Results
#### Information about tokens from the documentation
- Bearer tokens
  - They are valid for 15 minutes
  - Should be used for all functions that require authentication
- User tokens / cookies
  - They are valid for a few months
  - They should only used to get new bearer tokens

#### Tests in Java
- Header (not really useful information for us)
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
- Body (information that needs to be stored)
  - Bearer token
  - User ID
  - Valid time