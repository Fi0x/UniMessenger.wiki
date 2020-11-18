**Work on the verification if the user is already logged in and the bearer token is still valid**
- Changing the Storage class to get better Methods for verification
- Fixed a timestamp to json issue
  - Writing a timestamp to json doesn't work
  - Changed method to write the String of the ms time from the timestamp to the json file
  - Reading the timestamp now requires Integer parsing and creating a new timestamp
- Implemented the missing verification methods in WireLogin class
- Expiring time of bearer token is not read correctly from file
  - Had to change Integer parsing to long parsing