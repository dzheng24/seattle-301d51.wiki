The web is based on basic client/server architecture that can be summarized as follows: a client (usually a web browser) sends a request to a server using the HTTP protocol. The server answers the request using the same protocol. 

On the client side, an HTML form is nothing more than a convenient way to configure an HTTP request to send data to a server. This enables the user to provide information to be delivered in the HTTP request. 

The `<form>` element defines how the data will be sent. The two most important attributes are _action_ and _method_.

**The _action_ attribute**

The _action_ attribute defines where the data gets sent. You can either use a "relative" URL or "absolute" URL. 

**The _method_ attribute**

The _method_ attribute defines how data is sent. 

The **get** method is used by the browser to ask the server to send back a given resource. In this case, the browser sends an empty body. Because the body is empty, if a form is sent using this method, the data sent to the server is appended to the URL. **The form information is sent to the server as part URL parameters.**

The **post** method is the method the browser uses to talk to the server when asking for a response that takes into account the data provided in the body of the HTTP request. When the form is submitted using the _post_ method, you get no data appended to the URL, with the data included in the request body instead.**The form information is sent to the server as part of the request body.** 

