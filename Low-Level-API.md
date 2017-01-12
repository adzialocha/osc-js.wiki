Use `pack` or `unpack` methods to read or write binary OSC data. For even lower handling of the library you might want to have a look into the documentation of Atomic Type classes: https://doc.esdoc.org/github.com/adzialocha/osc-js/class/src/atomic/int32.js~AtomicInt32.html

### Examples

```js
const message = new OSC.Message('/some/path', 21)
const binary = message.pack() // returns a Uint8Array
```

```js
const msg = new OSC.Message()
msg.unpack(binary) // binary is a DataView instance
console.log(msg.args)
```

### Further Reading

- **Documentation:** Read about the [Message](https://doc.esdoc.org/github.com/adzialocha/osc-js/file/src/message.js.html) class or [Bundle](https://doc.esdoc.org/github.com/adzialocha/osc-js/class/src/bundle.js~Bundle.html) class.

https://doc.esdoc.org/github.com/adzialocha/osc-js/class/src/message.js~Message.html