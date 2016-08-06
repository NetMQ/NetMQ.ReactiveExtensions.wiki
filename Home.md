# FAQ

## Q. How to log out what the class is doing internally?

To avoid dependencies, this class deliberately does not depend on any existing logging framework.

You can pass a custom logger in when you instantiate the class:

`SubjectNetMQ<MyMessage> subject = new SubjectNetMQ<MyMessage>("tcp://127.0.0.1:56001", loggerDelegate: msg => Console.Write(msg));`

## Q. How does it know where to send messages?

Each message is routed according to it's class name. For example, if we had a class `MyClass`, the this would be equivalent to a Tibco subject of `MyClass`. 

Internally, it matches on the first 32 letters of the class name, as that is the limit for multicast routing.



