# FAQ

## Q. How to log out what the class is doing internally?

To avoid dependencies, this class deliberately does not depend on any existing logging framework.

You can pass a custom logger in when you instantiate the class:

`SubjectNetMQ<MyMessage> subject = new SubjectNetMQ<MyMessage>("tcp://127.0.0.1:56001", loggerDelegate: msg => Console.Write(msg));`



