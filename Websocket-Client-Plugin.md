### Basic setup

The `WebsocketClientPlugin` is the default plugin of osc-js. Usally you dont have to mention it explicitly, except when you need custom configuration.

It defaults to `ws://localhost:8080` for connecting to a WebSocket server.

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

### Further reading

- **Documentation:** Read about the `WebsocketClientPlugin` class [here](https://doc.esdoc.org/github.com/adzialocha/osc-js/class/src/plugin/wsclient.js~WebsocketClientPlugin.html).
