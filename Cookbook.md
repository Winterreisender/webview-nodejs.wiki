# Reduce the bundle size

Since v0.2.0, we use koffi as FFI package, you may see its node_modules size is up to 80MB but you can simply reduce it into 10MB(uncompressed):
1. Open `node_modules\koffi\build\2.5.0` folder (The version 2.5.0 may change)
2. Delete folders you won't use