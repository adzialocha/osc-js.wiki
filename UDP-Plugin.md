### Basic setup

A default Datagram (UDP) instance listening on `localhost:41234` and sending to `localhost:41235`

```js
const osc = new OSC({ plugin: new OSC.DatagramPlugin() })
osc.open() // bind udp socket to port 41234
```

### Options

The options can be passed on inside the `constructor`. The `open` or `send` message can also take individual options. This will then override the globally set options for their regarding methods.

```js
{
  type: 'udp4',         // @param {string} 'udp4' or 'udp6'
  open: {
    host: 'localhost',    // @param {string} Hostname of udp server to bind to
    port: 41234,          // @param {number} Port of udp server to bind to
    exclusive: false      // @param {boolean} Exclusive flag
  },
  send: {
    host: 'localhost',    // @param {string} Hostname of udp client for messaging
    port: 41235           // @param {number} Port of udp client for messaging
  }
}
```

### Examples

```js
const options = {
  open: {
    port: 9912
  }
}

const osc = new OSC({ plugin: new OSC.DatagramPlugin(options) })
osc.open()
```

```js
const osc = new OSC({ plugin: new OSC.DatagramPlugin() })
osc.open({ port: 9912 })
```

```js
const osc = new OSC({ plugin: new OSC.DatagramPlugin() })
osc.open({ port: 9912 })

// send only this message to `localhost:9002`
osc.send(new OSC.Message('/test'), { port: 9002 })
```

### Further reading

- **Example:** How to create an [OSC UDP server](https://github.com/adzialocha/osc-js/wiki/Node.js-Server) with osc-js.
- **Documentation:** Read about the `DatagramPlugin` class [here](https://doc.esdoc.org/github.com/adzialocha/osc-js/class/src/plugin/dgram.js~DatagramPlugin.html).