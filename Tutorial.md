# Introduction

This is a simple tutorial for begginers to use webview-nodejs. webview-nodejs is a Node.js binding to webview, which aims to make web-based desktop apps.

This tutorial is based on webview-nodejs@0.1.3, Node.js@18.12.1 and npm@9.1.2 on Windows 10.

## Prerequisites

1. `Node.js >= 12.22.0` (`>=10` if using v0.1.x)
2. Windows: [Webview 2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)  
macOS: None  
Linux: [webkitgtk2](https://webkitgtk.org/)

For more information, see [webview#prerequisites](https://github.com/webview/webview#prerequisites)

For webview-nodejs@0.1, Visual Studio C++ Build Tools (for Windows) and Xcode (for macOS) are needed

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

# Usage

## Basic Usage

1. Import the webview-nodejs

```js
const { Webview } = require('webview-nodejs');
```

2. Create a webview instance

```js
let w= new Webview();
```

3. Set the url, size and title of the webview window
```js
w.title("Hello World");
w.size(800,600); // WEBVIEW_HINT is an optional argument for MIN,MAX,FIXED window
w.navigate("https://example.com");
```

4. Run and show the webview
```js
w.show()
```
This will block the thread.

## Interact between Webview and Node.js

webview provide `bind`, `dispatch` and some other functions to interact between Webview and Node.js.

### Bind

`bind` can add a global function to Webview which calls a function in Node.js.

```js
webview.bind(
    functionName, (webview, arguments...) => {
       /* Your codes */
       return result;
    }
)
```

Here is a simple example where we add a `addInNode` function to our HTML, so that when we press the button, it as user to input two number by using `prompt` and then call the lambda function in Node.js to add them to `r` and return the result :

```js
const {Webview} = require('webview-nodejs');

let w = new Webview();
w.title("Hello");
w.size(600,600);
w.html(`
    <html><body>
    <button onclick="addInNode(prompt(), prompt()).then((r)=>alert(r))">
        Test
    </button>
    </body></html>
`);

w.bind("addInNode", (w,arg1,arg2)=>{           // The first parameter is the Webview and the rest are user's.
    let r = parseInt(arg1) + parseInt(arg2);   // This will run in Node.js
    console.log(r);                            // This will run in Node.js
    return r;                                  // return the result to webview
});

w.show();
```

### Eval

You can run code in webview directly from Node.js by calling `eval`:

```js
w.html(`
    <html><body>
    <button onclick="addInNode(prompt(), prompt());">
        Test
    </button>
    </body></html>
`);

w.bind("addInNode", (w,arg1,arg2)=>{
    let r = parseInt(arg1) + parseInt(arg2);  // This will run in Node.js
    console.log(r);                           // This will run in Node.js
    w.eval(`alert(${r})`);                    // `alert` will run in webview
    return r;                                 // return to webview
});
```
