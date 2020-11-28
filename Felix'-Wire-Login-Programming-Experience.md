## Setup
#### Implemented the general structure of the project
- Classes and folders
- Final Variables
  - Strings like the Wire API url
- CLI menu
- Methods to send HTTP requests
  - GET
  - PUT
  - POST (required for login)
- Added a class to put together the HTTP requests
- For easier building of json Strings, I created the StringBuilder class which I later replaced by a JSONParser library

## Login
#### Added sending of login requests
- Sending a login HTTP request via POST
- Added automatic login function for faster testing
- Wire has a persistent option for the login which I added
  - User is asked if he wants to stay logged in
  - HTTP login request contains information if this login should be persistent

#### Response check for login
- Verified if login was successful
  - Requires a response code 200

## Tokens
#### Reading HTTP responses
- I used the JSONParser for reading the body of HTTP responses I got from login requests

#### Handling Tokens
- In the storage class I saved the user id, bearer token and the expiring time of it which I got from HTTP response body
  - Expiring time is stored as a timestamp which adds some complications when writing it to a json file
  - Reading the expiring time from the file requires some parsing
- the bearer token and expiring time are saved in a file, so that the user is not asked for his credentials on each program start

## Verification
- Added some methods to the storage class to get easier access to the tokens
- Implemented the verification methods in WireLogin class
  - User credentials are not needed if the bearer token is still valid
  - User credentials are not needed if an access cookie is stored