The understanding of the Call Stack is vital to asynchronous programming.

A **call stack** is a mechanism for an interpreter to keep track of its place in a script that calls multiple functions --- what function is currently being run and what functions are called from within that function. 
* When a script calls a function, the interpreter adds it to the call stack and then starts carrying out the function.
* Any functions that are called by that function are added to the call stack further up, and run where their calls are reached.
* When the current function is finished, the interpreter takes it off the stack and resumes execution where it left off in the last code listing.

**Temporarily store**: When a function is invoked, the function, its parameters, and variables are pushed into the call stack to form a stack frame. This stack frame is a memory location in the stack. The memory is cleared when the function returns as it is pop out of the stack.

**Key Takeaways from the Call Stack**
* It is single-threaded: it can only do one thing at a time.
* Code execution is synchronous.
* A function invocation creates a stack frame that occupies a temporary memory.
* It works as a LIFO - Last in, First Out data structure. 

### Summary of Errors
**Reference errors** - when using a variable that is not yet declared

ex. foo = 'Hello' // Uncaught ReferenceError: foot is not defined

**Syntax errors** - when there is something that cannot be parsed in terms of syntax

ex. JSON.parse({'foo':'bar'}) // Uncaught SyntaxError

**Range errors** - try to manipulate an object with some kind of length and give it an invalid length 

**Type errors** - this types of errors show up when the type you are trying to use or access are incompatible; these are common in JavaScript

ex. var foo = {}
    foo.bar //undefined
    foo.bar.baz // Uncaught typeError: Cannot read property 'baz' of undefined
