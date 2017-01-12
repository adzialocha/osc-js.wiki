### Basic setup

A default WebSocket server instance listening on `ws://localhost:8080`.

```js
const osc = new OSC({ plugin: new OSC.WebsocketServerPlugin() })
osc.open() // start server on port 8080
```

### Options

The options can be passed on inside the `constructor` or `open` method (see example below).

```js
{
  host: 'localhost',    // @param {string} Hostname of WebSocket server
  port: 8080            // @param {number} Port of WebSocket server
}
```

### Example

```js
const osc = new OSC({ plugin: new OSC.WebsocketServerPlugin() })
osc.open({ port: 9912 })
```

### Further reading

- **Example:** How to create an [OSC WebSocket server](https://github.com/adzialocha/osc-js/wiki/Node.js-Server) with osc-js.
- **Documentation:** Read about the `WebsocketServerPlugin` class [here](https://doc.esdoc.org/github.com/adzialocha/osc-js/class/src/plugin/wsserver.js~WebsocketServerPlugin.html).

