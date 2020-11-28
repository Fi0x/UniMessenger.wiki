## Login
- Started with the general [structure of the project](https://github.com/Fi0x/SysAdmin/commit/03b916ca86ea7344bb9faf53ede92a75d3395f0a)
- Implemented sending of [HTTP POST requests](https://github.com/Fi0x/SysAdmin/commit/14e68edfdaa11fc019e3dbe46a5da5f2a251d9b1) since Wire login requires POST
- Added [HTTP PUT requests](https://github.com/Fi0x/SysAdmin/commit/14e68edfdaa11fc019e3dbe46a5da5f2a251d9b1) because they will be needed in the future
- Added [final Strings](https://github.com/Fi0x/SysAdmin/commit/14e68edfdaa11fc019e3dbe46a5da5f2a251d9b1) to store the [URL](https://prod-nginz-https.wire.com) of the Wire API
- Added [automatic login](https://github.com/Fi0x/SysAdmin/commit/14e68edfdaa11fc019e3dbe46a5da5f2a251d9b1) for faster testing
- Added a [class](https://github.com/Fi0x/SysAdmin/commit/14e68edfdaa11fc019e3dbe46a5da5f2a251d9b1) to put together the HTTP requests
- Verified if login was successful
  - Requires a response code 200
- For easier building of json Strings, I [created the StringBuilder class](https://github.com/Fi0x/SysAdmin/commit/14e68edfdaa11fc019e3dbe46a5da5f2a251d9b1)
- Wire has a persistent option for the login which I [added](https://github.com/Fi0x/SysAdmin/commit/14e68edfdaa11fc019e3dbe46a5da5f2a251d9b1)
  - User is asked if he wants to stay logged in

## Tokens
- Added an [external library](http://www.java2s.com/Code/Jar/j/Downloadjsonsimple11jar.htm) for handling json data
- Removed the resource directory because tokens will be stored somewhere else
- Started using the JSONParser for reading the HTTP response body
- Saving user id and bearer token in storage class
- Saving time when bearer token expires
- Merged Test branch from Kai to fWireTokens
- Simplified cookie parser from Kai with splitting string
  - [This website](https://stackoverflow.com/questions/3481828/how-to-split-a-string-in-java) was very helpful
- Moved the refresh method to the updater class since it will be used there in the future
- Had to save the bearer token in a file as well to enable update thread to reconnect when program starts

## Verification
**Work on the verification if the user is already logged in and the bearer token is still valid**
- Changing the Storage class to get better Methods for verification
- Fixed a timestamp to json issue
  - Writing a timestamp to json doesn't work
  - Changed method to write the String of the ms time from the timestamp to the json file
  - Reading the timestamp now requires Integer parsing and creating a new timestamp
- Implemented the missing verification methods in WireLogin class
- Expiring time of bearer token is not read correctly from file
  - Had to change Integer parsing to long parsing