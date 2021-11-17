Welcome to the nautilus_surface wiki!

HOSTIP-server: 0.0.0.0 or localhost

HOSTPORT-server: 4040

Text Networking:

Msgs will be objects in the form of: {"author": \<name\>, "body": \<content\>}
## SocketIo ##

| event name | data | description |
| ----- | ----- | --------------- |
| "Post Msg" | {"author": \<name\>, "body": \<content\> } | Send a message to post to the chat |
| "Get all Msgs" | [\<msg1\>, \<msg2\>, ...] | Array of msgs; chat history |
| "Request Msgs" | none | Triggers Get all messages |

### Ros pub/sub ###

| topic | data | description | 
| ----- | ----- | --------------- |
| /nautilus/text_chat | [\<msg1\>, \<msg2\>, ...] | Array of all msgs in the chat. We will want to make sure to keep all previous messages in order to keep track of history |

## Video Networking ##

| event name | data | description |
| ----- | ----- | --------------- |
| "send frame" | {"user": "name", "frame": Int16}| A single webcam frame from the user.|
| "get frame" | {"user": "name", "frame": Int16}| A single webcam frame from the other user.|

### ROS pub/sub ###

 