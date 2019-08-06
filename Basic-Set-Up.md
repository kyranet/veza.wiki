The most basic set up is a server. A server can be used as a "hub" for future clients to connect to, and it's available in both [IPC] and [TCP].

To create it, we will import `Server` from `veza` and create a new instance of it, giving it the identifier name for all of its clients, and then we will make it listen to connections.

```typescript
const { Server } = require('veza');

// We create a new instance of the server
const server = new Server('MyServer');

// We will listen to an IPC path
server.listen('/tmp/MyServer.sock');

// On Windows, the path must start with '//./pipe':
// server.listen('//./pipe/tmp/MyServer.sock');

// Alternatively we can use TCP
// server.listen(8999);
```

> **Note**: You can check more information about IPC paths in Node.js [here](https://nodejs.org/dist/latest-v12.x/docs/api/net.html#net_identifying_paths_for_ipc_connections).

Got your first server created? Congratulations!

---

Now it is time to create our first client, which will connect to our server. This can be in another process, even if it is not a fork or a child process of the server, if you used [IPC] it will only work if the client and the server are in the same machine, but if you plan on a multi-server set up, [TCP] must be used instead.

To create a client, we import `Client` from `veza` and follow the same steps to make a Server, but instead of using `listen`, you use `connectTo`:

```typescript
const { Client } = require('veza');

// We create a new instance of the server
const client = new Client('MyClient');

// We will listen to an IPC path
client.connectTo('/tmp/MyServer.sock');

// On Windows, the path must start with '//./pipe':
// client.connectTo('//./pipe/tmp/MyServer.sock');

// Alternatively we can use TCP
// client.connectTo(8999);
```

As you see, it is symmetrical with the server. You listen to 'X' and connect to 'X'.

If you finished this, feel free to hop into the next guide: Events!

[IPC]: https://en.wikipedia.org/wiki/Inter-process_communication
[TCP]: https://en.wikipedia.org/wiki/Transmission_Control_Protocol