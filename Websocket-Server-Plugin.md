### Basic setup

A default WebSocket server instance listening on `ws://localhost:8080`.

```js
const osc = new OSC({ plugin: new OSC.WebsocketServerPlugin() })
osc.open() // start server on port 8080
```

### Options

```js
{
  host: 'localhost',    // @param {string} Hostname of WebSocket server
  port: 8080            // @param {number} Port of WebSocket server
}
```

### Example

```js
const plugin = new OSC.WebsocketServerPlugin({ port: 9912 })
const osc = new OSC({ plugin: plugin })
osc.open()
```

### Further reading

- **Example:** How to create an [OSC WebSocket server](https://github.com/adzialocha/osc-js/wiki/Node.js-Server) with osc-js.
- **Documentation:** Read about the `WebsocketServerPlugin` class [here](https://doc.esdoc.org/github.com/adzialocha/osc-js/class/src/plugin/wsserver.js~WebsocketServerPlugin.html).

