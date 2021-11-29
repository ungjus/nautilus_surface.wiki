Welcome to the nautilus_surface wiki!

HOSTIP-server: 0.0.0.0 or localhost

HOSTPORT-server: 4040

Text Networking:

Msgs will be objects in the form of: {"author": \<name\>, "body": \<content\>}
## SocketIo ##

| event name | data | description |
| ----- | ----- | --------------- |
| "Post Msg" | {"author": \<name\>, "body": \<content\> } | Send a message to post to the chat |
| "Webcam Display" | [\<msg1\>, \<msg2\>, ...] | Array of msgs; chat history |
| "Request Msgs" | none | Triggers Get all messages |

### Ros pub/sub ###

| topic | data | description | 
| ----- | ----- | --------------- |
| /nautilus/text_chat | [\<msg1\>, \<msg2\>, ...] | Array of all msgs in the chat. We will want to make sure to keep all previous messages in order to keep track of history |

## Video Networking ##

Msgs will be objects in the form of: {"author": \<name\>, "frame": \<Int16 image\>}

| event name | data | description |
| ----- | ----- | --------------- |
| "send frame" | {"author": "name", "frame": Int16}| A single webcam frame from the user.|
| "get frames" | [{"author": "name", "frame": Int16}]| A list of single webcam frames from each user.|
| "Request frames" | none | Triggers get frames |

### ROS pub/sub ###

| topic | data | description | 
| ----- | ----- | --------------- |
| /nautilus/video_chat | [\<imgmsg1\>, \<imgmsg2\>, ...] | Array of all frames of all users in video chat.