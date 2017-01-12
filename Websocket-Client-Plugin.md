Defaults to `localhost:8080` for connecting to a Websocket server. This is the default plugin. Read more about it [here](https://doc.esdoc.org/github.com/adzialocha/osc-js/class/src/plugin/wsclient.js~WebsocketClientPlugin.html).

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