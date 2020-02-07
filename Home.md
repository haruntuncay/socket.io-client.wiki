## Basics
This library uses `socketio_client.Socket` in order to expose its api to users. Its contructor is package private, so you can't instantiate it directly from your code. Instead, the library exposes a builder class named `socketio_client.IO`.
Here is an example of a `socketio_client.Socket` that connects to a server at endpoint `http://localhost:3000/`.
```
Socket socket = IO.of("http://localhost:3000/")
                  /* any options */
                  .socket();
socket.open();
```

## Options
Since this library exposes `socketio_client.IO` as a builder for sockets, it also takes on the responsibility of configuring them. Available options, there explanations and default values are detailed below.

- **`String[] transports`**, this option indicates which transports (polling or websocket) the client wants to use.
Available choices are `PollingTransport.NAME` and `WebSocketTransport.NAME`, which respectively causes polling and websocket transports to be used.

  **Note**: By default, `transports` array includes both of these values, which causes the transport to start with polling connection, and then upgrade to websocket connection, if possible. ..
  
  If you want to use only one of them explicitly, you can use `pollingOnly()` or `webSocketOnly()` options do specify. For example:
```
Socket socket = IO.of("http://localhost:3000/")
                  .pollingOnly() // will use polling transport only.
                  .socket();

Socket socket = IO.of("http://localhost:3000/")
                  .webSocketOnly() // will use websocket transport only.
                  .socket();
```