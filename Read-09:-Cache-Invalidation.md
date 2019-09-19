An analogy from the reading that explains **promise**:
* Think of the "producing code" as a singer. The "producing code" that does something and takes time; for example, a code that loads the data over a network.
* Think of the "consuming code" as the fans. The "consuming code" that wants the result of the "producing code" once it's ready. Many functions may need that result.
* A _promise_ is a special JavaScript object that links the "producing code" and the "consuming code" together. In terms of the analogy, this is the "subscription list". The "producing code" takes whatever time it needs to produce the promised result, and the "promise" makes that result available to all of the subscribed code when it's ready. 

### Promise API
There are 5 static methods in the Promise class.
1. **Promise.all** takes an array of promises and returns a new promise. The new promise resolves when all listed promises are settled and the array of their results becomes its result. The order of resulting array members is the same as source promises. If any of the given promises rejects, then it becomes the error of Promise.all, and all other results are ignored.

2. **Promise.allSettled** waits for all promises to settle. The resulting array has:
* {status:"fulfilled", value:result} for successful responses
* {status:"rejected", reason:error} for errors. 

3. **Promise.race(promises)** waits for the first promise to settle, and its result/error becomes the outcome.

4. **Promise.resolve(value)** makes a a resolved promise with the given value. It's rarely need in modern code.

5. **Promise.reject(error)** makes a rejected promise with the given error. This method is almost never used in practice. 

*Of these five, **Promise.all** is the most common in practice. 


