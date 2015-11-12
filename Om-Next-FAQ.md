### How can I implement optimistic commits?

### How can I delay loads?

### How do I communicate with the server?

Provide a function to the `:send` key of the reconciler's parameter map (along with `:state` and `:parser`). This will be a function which takes two parameters: the EDN of the query expression fragment that will be passed to the server, and a callback to handle the response. Om will provide the callback, your function just needs to make the request and ensure that the callback receives, as its one argument, data in the format of an EDN result of a query expression -- for example by simply reading a transit-json response from the server back into EDN. [Example](https://github.com/swannodette/om-next-demo/blob/master/todomvc/src/cljs/todomvc/util.cljs#L15)