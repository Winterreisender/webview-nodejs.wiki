# Introduction

This is a simple tutorial for begginers to use webview-nodejs. webview-nodejs is a Node.js binding to webview, which aims to make web-based desktop apps.

This tutorial is based on webview-nodejs@0.1.3, Node.js@18.12.1 and npm@9.1.2 on Windows 10.

## Prerequisites

Common:
- Node.js 10 and later

Windows:
- [Webview 2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)

Linux:
- [webkitgtk2](https://webkitgtk.org/), you can install it using apt: 
```sh
sudo apt-get install libwebkit2gtk-4.0-dev
```

## Setup

This section will help you build a basic webview-nodejs application from ground up.

**Step 1**: Created and change into a new directory
```sh
mkdir myapp
cd myapp
```


**Step 2**: Initialize your project and install webview-nodejs
```sh
npm init
npm install webview-nodejs
```

**Step 3**: Created and edit a `index.js`
```js
// index.js
const { Webview } = require('webview-nodejs');

let w = new Webview();
w.title("Hello World");
w.size(800,600);
w.navigate("https://example.com");
w.show();
```

**Step 4**: Run `index.js`
```sh
node index.js
```

**Step 5(Optional)**: Add a script to package.json  
Add `"start": "node index.js"` to `package.json` so that you can start you application by `npm start`
