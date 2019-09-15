**Node** is built on Google Chrome's V8 JavaScript engine; the _V8 engine_ is the open-source JavaScript engine that runs in the Chrome, Opera, and Vivaldi browsers; it was designed with performance in mind, and is responsible for compiling JavaScript directly to native machine code that our computers can execute. **Node** is a program that we can use to execute JavaScript on our computers. It's a JavaScript runtime. Node programs are not executed in a browser.

_npm_ - Node Package Manager; npm is the world's largest software registry.There are over 600,000 packages of JavaScript code available to download. 

One of the biggest use cases for Node is running JavaScript on the server. 

**The Node.js Execution Model**

When connected to a traditional server, it will spawn a new thread to handle that request. For an I/O operation such as interacting with a database, the execution of the code is blocked until the operation has completed. This can be potentially very inefficient, as the server will spawn new threads to deal with new requests while an operation is happening. 

Node.js is single-threaded and event-driven, which means that everything that happens in Node is in reaction to an event. For example, when a new request comes in, the server will start processing it. If it then encounters a blocking I/O operation, instead of waiting for this to complete, it will register a callback before continuing to process the next event. When the I/O operation is finished, the server will execute the callback and continue working on the original request. 

**What kind of Apps is Node.js Suited To?**

Node is particularly suited to building applications that require some form of real-time interaction or collaboration; it's also a good fit for building APIs where you're handling lots of requests that are I/O driven (i.e. perform operations on databases). 

**Advantages of Node.js**

Besides speed and scalability, Node.js is great for developers because it allows us to do everything in the same language. 
Node also speaks JSON, which is the most important data exchange format on the Web. JSON is ideally suited for consumption by a JavaScript program, because when working with Node, data can flow neatly between layers without the need for reformatting. 

Lastly, since most of us already use JavaScript, transitioning to Node is easier compared to other server-side languages. 

  
