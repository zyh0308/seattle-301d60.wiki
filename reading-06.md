* **Node.js** is a JavaScript runtime built on Chrome’s V8 JavaScript engine.1. 
*  As you’re only targeting one runtime (a specific version of the V8 engine), this means that you can write your JavaScript using the latest and most modern syntax. It also means that you don’t generally have to worry about compatibility issues, as you would if you were writing JavaScript that would run in different browsers.
* Node comes bundled with a package manager called npm. To check which version you have installed on your system, type npm -v.
* **node_modules** This is where npm has saved lodash and any libraries that lodash depends on.
* open the package.json file, you’ll see lodash listed under the dependencies field.
* **Node.js** is single-threaded. It is also event-driven, which means that everything that happens in Node is in reaction to an event
* the downside- Node runs in a single thread does impose some limitations
* Another of Node’s big pluses is that it speaks JSON. JSON is probably the most important data exchange format on the Web, and the lingua franca for interacting with object databases (such as MongoDB)
