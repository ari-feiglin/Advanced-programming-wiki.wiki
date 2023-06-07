Our server functions using both http requests and web sockets.
When a client logs in, they must send a sign in event of the name `set user`, which contains the token provided to them by the server (as well as a callback).
This event allows the server to associate the username client's username with the connected socket.
The server actually adds the socket to a room whose name is the user's username, and so any message directed to this user can simply be sent to this room.

After sending a `set user` event, the client only listens to messages from the server: it sends no more messages of its own.
When the server receives an http request which requires immediately notifying another client (other than the requesting client), it uses websockets to communicate this.
There are three such events: sending a message, creating a chat, and deleting a chat.

When a client sends a message, it sends an http request to the server with the content of the message.
The server responds with an http response consisting of all the metadata for the message, but **the correct course of action for the client is to ignore this response** (if it succeeds, ie if the status is 200).
This is because the server will also send a message via web sockets to clients connected to that chat, and so the client will receive this message from its socket as well.
In order to not process the response twice, one of the responses must be ignored.

The reason for sending this message back to the sending client via websockets is because the sending user may have multiple clients open.
Thus these clients must also receive this response (which can only be done via websocket).
So if the server were to not send the message to the sender via websocket, these other clients of the sender would not receive the message and so a discrepancy would form between the sending user's multiple clients.

The server does still respond with a http response in order to satisfy the conditions of the API.
But our react app (client) takes into account that our server deals with messages as above and therefore will not update its messages only from a http response.
So for example if you were to connect our client to the swagger server, if a user sent a message it would not be immediately shown on screen, the current chat would have to be reloaded (because getting messages for a chat is done entirely through http).

For similar reasons, the process for creating and deleting chats is similar as above: an http request from a client is sent to the server, the server responds with an http response to the origin client as well as a socket message to all impacted parties (which includes the origin client).
So our client ignores the http response (if it's not an error), and all of the handling for these events are done after getting a socket message from the server.
On the swagger server for example, if you create a chat, you will only see it if you log out and log back in again.

**Note:** this above process only affects our client because it expects extra features from the server.
The server still supports the requested API.
