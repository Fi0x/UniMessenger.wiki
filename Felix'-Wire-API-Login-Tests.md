# Goal
**Finding out which URL to use to send HTTP Requests to Wire**

# Procedure
## Analysis of the Wire API
#### Testing login function on [this website](https://staging-nginz-https.zinfra.io/swagger-ui/)
- Using multiple different accounts

#### Searching for Wire packets with Wireshark
- Filtering for IP
- Filtering for HTTP

#### Testing in Java with URL from Kai
- Using base URL from Kai
- Adding API endings
- Creating POST requests in test branch
- Printing responses in console

## Results
#### Website
- Response code 400
  - Wrong syntax in json body
- Response code 403
  - Invalid credentials
- Response code 420
  - No further information
  - Probably too frequent login requests (Should be 429)

#### Wireshark
- Nothing found

#### Tests in Java with URL from Kai
- Difficult to put POST request together
- Response code 200
  - Successful login
  - Contains multiple parts
    - TTL
    - access token
    - user id
    - token type
- Due to the painful json format, we might need to use a parser