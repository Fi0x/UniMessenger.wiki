# Goal
**Finding out how to use and work with /conversations GET requests**

# Procedure
## Analysis of the Wire API
#### Testing the function on [this website](https://staging-nginz-https.zinfra.io/swagger-ui/)
- Using our test account to send requests that require authentication
- Finding out what headers / bodies are required to get a useful response

#### Testing in Java
- Sending GET request with empty body and accept text/html header
- Adding ?access_token=[bearerToken] to the url
- Adding cookie accessCookie header
- Changing the html header to json

## Results
#### Website
Using out test account did not work correctly since the webiste does not use the correct wire API url

**/conversations**
- Not more than 500 conversations are returned
- Parameters
  - size
    - maximum number of conversations to return
  - start
    - id to start from
    - might be useful to display more than 500 conversations with multiple requests
  - ids
    - not more than 32 per request
- Response codes
  - 200: All good
  - 401: Authorization required
  - 406: Wrong accept header
- Returns html by default

**/conversations/ids**
- Not more than 1000 IDs are returned
- Parameters
  - size
    - maximum number of IDs to return
  - start
- Response codes
  - 200: All good
  - 401: Authorization required
- Returns html by default

#### Tests in Java
- Sending only the "accept html" header results in a 401 code
- Adding the bearer token results in the same response
- Adding the accessCookie as header doesn't change the result
  - In [this](https://docs.wire.com/understand/api-client-perspective/authentication.html) documentation they say that the accessCookie is only used for getting a new bearer token
- Removing the accessCookie again and sending application/json as accept header works