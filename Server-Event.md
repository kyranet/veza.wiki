As said in the [Setting Up](https://github.com/kyranet/veza/wiki/Setting-Up) page, the `Server` class extends the [`EventEmitter`](https://nodejs.org/api/events.html) class. This means that we can make use of events in Veza.


> **Want to see a more compact list of the events? Refer to [Veza's Documentation](https://veza.js.org/classes/server.html#on)**

| Event Name | Arguments | Description |
|------------|-----------|-------------|
| `open`| None | This event is emitted when the server opens |
| `close ` | None | This event is emitted when the server is closed |
| `connect` | `client: ServerSocket` | This event is emitted when a connection is successfully initiated |
| `disconnect` | `client: ServerSocket` | This event is emitted when a connection is destroyed/disconnected |
| `raw` | `data: Uint8Array, client: ServerSocket` | This event is emitted when the socket receives data |
| `message` | `message: NodeMessage, client: ServerSocket` | This event is emitted when the server has finished processing raw data (e.g. Gluing toghether split messages) |
