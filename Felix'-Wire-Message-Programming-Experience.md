# Message sending

# Message receiving

# Message encryption
- Sending an unencrypted message results in a 999 error on the recipients end
- Using the Cryptobox to encrypt the messages to send
- Sending an encrypted message results in a 204 error on the recipients end
  - Device ID of the sender changed
  - Maybe we store the wrong client ID?
- Need to implement the function to remove all clients of an account
- Encountered the problem that the java HttpClient doesn't support DELETE
- Deleted clients manually
- Sending a message now has the following outcome
  - Result: success
  - Web-Client: displays correct message
  - Web-Client Felix: displays correct message
  - Web-Client Kai: displays correct message
  - Phone Kai: Still crash
  - Phone Felix: doesn't receive messages since a few days