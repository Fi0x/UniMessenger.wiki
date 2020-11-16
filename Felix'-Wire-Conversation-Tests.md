# Goal
**Finding out how to use and work with /conversations GET requests**

# Procedure
## Analysis of the Wire API
#### Testing the function on [this website](https://staging-nginz-https.zinfra.io/swagger-ui/)
- Using our test account
- Finding out what headers / bodies are required

#### Testing in Java 

## Results
#### Website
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