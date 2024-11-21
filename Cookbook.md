# Reduce the bundle size

Since v0.2.0, we use koffi as FFI package, you may see its node_modules size is up to 80MB but you can simply reduce it into 10MB(uncompressed):
1. Open `node_modules\koffi\build\2.5.0` folder (The version 2.5.0 may change)
2. Delete folders you won't use

# Work with bun
[Bun](https://bun.sh/) can seamlessly install `webview-nodejs`, by two commands:
```bash
bun add webview-nodejs
bun pm trust libwebview-nodejs
```
or one command
```bash
bun i --trust webview-nodejs
```

Also, there's a bun binding: [webview-bun](https://github.com/tr1ckydev/webview-bun).