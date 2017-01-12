See this example on how to create an [OSC WebSocket Server](https://github.com/adzialocha/osc-js/wiki/Node.js-Server). Read about the WebSocket Server Plugin [here](https://doc.esdoc.org/github.com/adzialocha/osc-js/class/src/plugin/wsserver.js~WebsocketServerPlugin.html).

A default WebSocket server instance listens on `ws://localhost:8080`.

```js
const osc = new OSC({ plugin: new OSC.WebsocketServerPlugin() })
osc.open() // start server on port 8080
```