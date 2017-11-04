Webpack throws warnings like `Module not found: Error: Can't resolve 'bufferutil'` or similar when trying to bundle an application for browser environments.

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