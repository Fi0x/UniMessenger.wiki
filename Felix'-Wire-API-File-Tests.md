# Goal
**Finding out how to send and receive files in Wire**

# Procedure
## Analysis of the Wire API
#### Getting information from the [List of Operations](https://staging-nginz-https.zinfra.io/swagger-ui/)

#### Analyzing the Wire repositories on GitHub
- [Wire xenon](https://github.com/Fi0x/SysAdmin/wiki/Felix'-Wire-API-File-Tests#wire-xenon-repository)
- [Wire lithium](https://github.com/Fi0x/SysAdmin/wiki/Felix'-Wire-API-File-Tests#wire-lithium-repository)

#### Testing in Java
- Checking the notification received when another client sends a file

## Results
### List of Operations
Since there are no special HTTP requests to get files, audio messages, videos or pictures, the website could not help us.

### Analyzing the wire repositories
#### Wire xenon ([repository](https://github.com/wireapp/xenon))
This repository provided some useful classes that are also added in lithium. The classes we thought might be important are: AudioPreview, FileAssetPreview, VideoPreview, AudioAsset, FileAsset, Picture, VideoAsset. These classes all implement the Igeneric interface and the four classes that are not called Preview additionally implement the IAsset interface. More information about these classes will be in the litium analysis.

The other classes we found and did not analyze yet are: AttachmentMessage, AudioMessage, ImageMessage, VideoMessage. These classes implement the MessageAssetBase.

#### Wire lithium ([repository](https://github.com/wireapp/lithium))
Since the litium repository clones the xenon files, we started by analyzing the classes we found in xenon and searched for code that calls these classes. We found out the following about these classes:
- **AudioPreview** implements IGeneric
- **FileAssetPreview** implements IGeneric
  - Is always created and sent before FileAsset
  - Is sent as a normal message
- **VideoPreview** implements IGeneric
- **AudioAsset** implements IGeneric and IAsset
- **FileAsset** implements IGeneric and IAsset
  - Only the first two constructors are used, the one that contains an asset key is never called.
  - FileAssetPreview is always created and sent to the user before
  - This is uploaded to the server and then the assetKey and assetToken are set
  - The last step is to send a message with this as content to the recipient
- **Picture** implements IGeneric and IAsset
- **VideoAsset** implements IGeneric and IAsset

### Tests in Java
#### Reading the notification received by a sent file
By analyzing the HTTP response, we found out, that the body contains the exact same information as a ping and text message do. This happens because the entire generic message gets encrypted and therefor it is not possible to know what type of a message you received until you decrypt it.

With this knowledge, we added a print right after the decryption of the message that shows us some more information about the decrypted generic message. The following table shows the booleans we tested and the message types they are active with
- Asset: **Picture**, **Document (twice)**, **PNG (twice)**, **Video (three times)**, **Gif (second)**, **Voice message (twice)**
- Text: **Normal text**, **Gif (first)**, **Link**, **Emoji**, **@person**
- Knock: **Ping**
- Calling: **Voice call**, **Voice call ended**, **Video call**, **Video call ended**
- Confirmation: **Chat partner received message (twice)**
- Deleted: **Picture deleted**, **Document deleted**, **PNG deleted**, **Video deleted**, **Gif deleted**
- Edited: **Edited text**
- Ephemeral: **Timed text**
- Location: **Location**
We tested the following booleans as well, but they were always false
- Availability
- Button Action
- Button Convirmation
- Cleared
- Client Action
- Composite
- External
- Hidden
- Image
- Read
- Reaction

As you can see, there are sometimes two messages at once. By looking at the lithium code it seems like there is a preview that is sent first, and after that the real file gets sent.