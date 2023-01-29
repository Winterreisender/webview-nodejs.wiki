## 1. Async function in Node.js won't work

Due to the limitations of webview, `setInterval` won't work after calling Webview.show(), even in Node.js Workers and other bindings.

Workaround: https://github.com/Winterreisender/webview-nodejs/wiki/Limitations-and-Workarounds  
Related: https://github.com/Winterreisender/webview-nodejs/discussions/7 
