### Websocket Server Example

This opens a WebSocket Server reachable on address `ws://localhost:9912`. You can parallely write an browser application now to send OSC data back and forth between clients and server.

```js
const OSC = require('osc-js')

const plugin = new OSC.WebsocketServerPlugin({ port: 9912 })
const osc = new OSC({ plugin: plugin })

// listen for invoing messages

osc.on('/test', (message) => {
  console.log(message.args)
})

// sent messages frequently when socket is ready

osc.on('open', () => {
  setInterval(() => {
     osc.send(new OSC.Message('/response', Math.random()))
  }, 1000)
})

osc.open() // start server
```

### Bridge Server Example

This method is useful for building a link between Webapplications inside the browser and other applications who are not capable of WebSocket networking (for example like Max/MSP). With the help of a "bridge" inbetween the the browser and the other software it is possible to communicate.

1. Write a simple webpage. The library will use a WebSocket client by default.

  ```html
  <button id="send">Send Message</button>
  <script type="text/javascript" src="dist/osc.min.js"></script>
  <script type="text/javascript">
    var osc = new OSC();
    osc.open(); // connect by default to ws://localhost:8080

    document.getElementById('send').addEventListener('click', function() {
      var message = new OSC.Message('/test/random', Math.random());
      osc.send(message);
    });
  </script>
  ```

2. Write a Node app (the "bridge" between your UDP and WebSocket clients).

  ```js
  const OSC = require('osc-js')

  const config = { udpClient: { port: 9129 } }
  const osc = new OSC({ plugin: new OSC.BridgePlugin(config) })

  osc.open() // start a WebSocket server on port 8080
  ```

3. Create your Max/MSP patch (or PD, or SuperCollider or whatever you need).

  ```
  [udpreceive 9129] // incoming '/test/random' messages with random number
  ```