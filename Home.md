Welcome to the nautilus_surface wiki!

HOSTIP-server: 0.0.0.0 or localhost

HOSTPORT-server: 4040

Text Networking:

- SocketIo

| event name | data | description |
| ----- | ----- | --------------- |
| "send text" | {"author": "name", "content": "Text Content" }| description |
| "get text" | ["text", "text"] |

- Ros pub/sub

| topic | data | description | 
| ----- | ----- | --------------- |
| /nautilus | {"author": "name", "content": "Text Content" } | description |

Video Networking (still working on it, finished by Sunday):

| event name | data | description |
| ----- | ----- | --------------- |
| "send frame" | {"user": "name", "frame": CompressedImage (UInt8)}| A single webcam frame from the user.|
| "get frame" | {"user": "name", "frame": CompressedImage (UInt8)}| A single webcam frame from the other user.|
 