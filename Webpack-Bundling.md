Webpack throws warnings like `Module not found: Error: Can't resolve 'bufferutil'` or similar when trying to bundle an application for browser environments.

### Webpack configuration

To build the library with Webpack or similar tools without errors, use the `alias` configuration and point the module to `node_modules/osc-js/lib/osc.browser.js`. Example:

```js
// ... your webpack.config.js
resolve: {
    alias: {
      'osc-js': getPath('./node_modules/osc-js/lib/osc.browser.js'),
    },
},
```

`osc.browser.js` is a special build of `osc-js` without requiring any dependencies. While the library usually automatically detects if a needed context is given, you still have to use `osc.browser.js` for tools like Webpack.

### Plugin usage

`WebsocketBrowserPlugin` is used as a [default](https://github.com/adzialocha/osc-js/blob/master/entry/osc.browser.js#L6) when selecting `osc.browser.js` for your Webpack project. Other plugins as `WebsocketClientPlugin` will *not work* when using that file. Make sure to you use `WebsocketBrowserPlugin` explicitly when overriding the default - for example:

```js
const osc = new OSC()

const plugin = new OSC.WebsocketBrowserPlugin({
  host: 'localhost',
  port: 44121,
})

osc.open({ plugin })
```

### Example project

See [https://github.com/adzialocha/osc-js-webpack-example](https://github.com/adzialocha/osc-js-webpack-example) for a simple example project with webpack and osc-js.