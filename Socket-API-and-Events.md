
# Socket API and Events

## API
- **`Socket#open()`**, connect this configured socket instance to the appropriate socket.io server. `Socket.CONNECT` event will be emitted to let users know when the socket.io connection is established.

- **`Socket#close()`**, close/disconnect this socket from the server. This doesn't necessarily mean that the connection itself will be closed, since socket.io uses multiplexing and one connection could be handling multiple sockets. But if this was the only socket manages by that connection, the connection itself will be closed too. Emits `Socket.DISCONNECT`.

- **`Socket#send(Object... args)`**, emits an event named `"message"` to the  server with `args` as its data. Analogous to calling `Socket.emit("message", args);`.

- **`Socket#emit(String event, Object... args)`**, emits an event to the server with `event` as the event name and `args` as its data. You can pass an instance of `socketio_client.Ack` to be notified when this event is received by the server. An example:
```
socket.emit("eventName", "data", (Ack) args -> {  
    System.out.println("Server sent an acknowledgement with " + args + " as data.");  
});
```
To understand why the cast is necessary in this example, [take a look at this](https://stackoverflow.com/questions/40086560/java-vararg-pass-lambda-and-values), or you can explicitly pass an `Object[]` as the second argument to eliminate the need for cast.
```
socket.emit("eventName", new Object[]{"data"}, args -> {  
    System.out.println("Server sent an acknowledgement with " + args + " as data.");  
});
```

- **`String Socket#getSocketId()`**, returns the socket id that is used by socket.io to identify this session.
- 
- **`socketio_client.Manager Socket#getManager()`**, returns the manager instance that manages this client socket. See [manager](/Managers) for details.


 ## Events
The `socketio_client.Socket` class exposes some events that clients can listen to, by registering a callback that will be triggered on said event. The api looks like this, `socket.on(String eventName, common.Observable.Callback callback)`, where `common.Observable.Callback` is a functional interface whose only method is `void call(Object... args)`. The events that are emitted by Socket instances and their meanings are defined below.

- **Socket.CONNECT**, emitted when the socket is considered connected. For a socket to be considered connected, a CONNECT packet has to be received. 

- **Socket.ERROR**, emitted when an unforeseen circumstance happens. It can be anything from an exception to irrecoverable connection error. If any, information about the error will be shared with the client as the parameter of callback.

- **Socket.ERROR_PACKET**, emitted when the server sends an error packet. This is different and **Socket.ERROR** as this one just indicates that a socket.io packet with **ERROR** as the type is received.

- **Socket.DISCONNECT**, emitted when the socket instance is closed/disconnected. This event designated a successful disconnection rather than an erroneous closing or loss of connection. The connection can be closed/disconnected either by the client by calling `Socket#close()` on the instance or by the server.

- **Socket.PING**, emitted when a PING packet is written.  

- **Socket.PONG**, emitted when a PONG packet is received.  

- **Socket.ABRUPT_CLOSE**,  emitted when the underlying connection is abruptly closed due to a connection error or when the connection can't be made because the server is not open.

- **Socket.CLOSE**, emitted when the the underlying manager implementation, and therefore the connection itself, is closed.  

- **Socket.RECONNECT_ATTEMPT**, emitted when a reconnect attempt is made. Reconnect attempts will only be made if the connection is closed abruptly. This means, when you or the server closes the connection willingly, no reconnect attempt will be made.

- **Socket.RECONNECT_FAIL**, emitted when maximum number of reconnect attempts is made and reconnection still failed.

- **Socket.UPGRADE**, emitted when an upgradable transport successfully moves to websocket transport from polling transport.

- **Socket.UPGRADE_ATTEMPT**, emitted when an upgrade attempt is about to be made.

- **Socket.UPGRADE_FAIL**, emitted when the upgrade attempt is failed.
