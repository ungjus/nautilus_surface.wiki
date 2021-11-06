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

Video Networking:

- 