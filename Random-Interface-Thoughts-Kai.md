# Interface Thoughts

## General

Split in 2 groups, API-Interface -> Logic and Logic -> Api-Interface
Seperate interfaces for the directions
Interface methodes grouped by the class that has to implement them

## Login 

### API-Interface -> Logic (fit into retrun values?)

- Handle Loginsresponse
- Handle Logoutresponse

### Logic -> Api-Interface

- Send login request to Server
- Logout

## Updater

### API-Interface -> Logic 

- NewMessageHandler
- ConnectionFailedHandler


### Logic -> Api-Interface

- Check for new Messages (autonomously?)
- Refresh access (autonomously?)

## Comunications

### API-Interface -> Logic

- MessageRecieve
- ChatsListRevieve

### Logic -> Api-Interface

- MessageSend
- ListChats
- OpenChat (new chat?/Groupe chat)