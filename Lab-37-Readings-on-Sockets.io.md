## Readings include:

* https://medium.com/dailyjs/combining-react-with-socket-io-for-real-time-goodness-d26168429a34
* https://www.valentinog.com/blog/socket-io-node-js-react/
* https://socket.io/
* https://www.npmjs.com/package/socket.io-client
* https://www.npmjs.com/package/socket.io-react

## Notes

The first two articles present compelling demo projects. The other links are documentation/code links for sockets.io and useful npm packages.

And here is a useful article on namespaces for "rooms":
* https://socket.io/docs/rooms-and-namespaces/#rooms

With Sockets.IO, we are doing something different from our regular pattern of pulling data from the server to the client via requests. Instead, the server will push data to the client as it changes.

This model works well for use cases such as gaming, chatting, and trading. This approach can also be used in normal apps, where its adoption makes those apps feel faster and more responsive. 

Websockets are long running duplex channels between the client and server. They allow real time client & server two way communication via a full duplex channel over a single TCP connection. The server's most important task is to handle a connection of a client, which enables the server to publish (emit) events to that client. 

Because the server has access to a connected client, the server can respond to events being emitted from the client. Conceptually, it can be thought of as a server side event handler for a specific event from a specific client.

Sockets.IO works by means of Node.js events: it listens for a connection event, fires a function in response, and emits a message (which is basically also an event). Although Sockets.IO uses WebSocket as an underlying transport protocol, it is a different thing. 

The second post contains several useful links to follow
 on Node.js event-driven architecture:
* https://medium.freecodecamp.org/understanding-node-js-event-driven-architecture-223292fcbc2d
* https://nodejs.org/dist/latest-v8.x/docs/api/events.html)



