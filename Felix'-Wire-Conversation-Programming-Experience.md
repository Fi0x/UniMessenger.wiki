## Store conversations
- Creating general structure to request, receive and handle HTML conversation packet
- Using the JSONParser library to read the body and store data of each conversation as WireConversation object
- Used multiple private methods in WireConversation class for better overview
- Storing all conversations in WireStorage class
- Had to remove enums from Conversation and Person classes for easier json to variable conversion
- Completed getAllConversationNames method to test if storage works

## Listing conversations
- Using the Data interface to get a list of all conversation names
- Printing all conversations
- Changed the interface to return all ids instead of names, so I have to first get the name to a given ID

## Selecting a conversation
- Changed the return value of the conversationNames method to an ArrayList instead of a String array for easier access
- Storing all names that match the user-input in a new list
  - Had to remove "null" names from the original list to fix an error
- Check how many names are in the matching names list
- If there are more than 1 or 0 matches, ask the user again which chat he would like
- Save the selected name
- Changed the interface to return ids instead of names, to it's easier to get the correct conversation