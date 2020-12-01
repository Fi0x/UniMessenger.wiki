# Receiving a Ping
## Tests
The List of Operations for the Wire API has no information about "Pings", but since we already receive notifications, we can easily read the content of the HTTP responses from the server when we send a Ping.

## Results
The type of notification for a Ping is the same as for normal messages. The only difference between a normal message and a Ping is the encrypted text that is carried. A Pings message is always "". This can be used to find out which message is an actual message and which is a Ping.

## Implementation
To enable our program to receive Pings and identify them as such, we added an additional if-statement after the decryption of the message content. This statement checks if the message is "" and declares it as a Ping if so. A Ping is handled very similar to a normal message in our program, with the only difference being that a received Ping instantly displays a message to the user.

# Sending a Ping
## Tests
The test results from receiving a Ping seemed promising to work for sending one as well. But sadly the only reaction we get when we send an empty message is that the web-client received a normal message with no content. Something else we can analyze which helped us in the past are the wire-repositories on GitHub, especially the xenon and helium repositories.

## Results
While analyzing the wire-xenon repository on GitHub I found a class that is called "PingMessage". Unfortunately it did not contain anything helpful, but the second class I found, called "Ping", implemented the IGeneric interface, which we already use in our implementation. This interface is necessary to generate messages that can be accepted by other wire clients. The createGenericMsg() method of the Ping class contains a message-builder that uses some "Knock" methods from the GenericMessage class. This leads me to the conclusion that the Knock from the GenericMessage is the same as the Ping in Wire.

## Implementation
Because we already implemented message sending and encrypting, it is pretty easy to add the Wire Ping. For the user we added an option to Ping in a chat. This calls the normal message send method, but hands over an empty String as message text. Since a normal message can't contain an empty text field, we can easily distinguish between a ping and a message. To generate a ping message we added a method in the WireCryptoHandler class that is called as an alternative to the getByteStreamFromMessage method. Both methods do the same, with the difference that the ping method creates a "Knock" message. The generated Ping message then gets returned to the MessageSender class where it is sent to all clients.