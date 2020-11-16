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
- Response codes
  - 200: All good
**/conversations/ids**
- Not more than 1000 IDs are returned
- Response codes
  - 200: All good

#### Tests in Java