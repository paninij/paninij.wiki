# Capsule Messages
Message instances are created when a procedure is invoked on capsule. There are different types of messages for different procedure return types. Ideally, all messages would be "Duck Futures." Duck futures are transparent proxies for the returned value of a procedure. Duck futures are created by extending the class of the value that they're wrapping. However, not all classes can be extended (Finals classes, primitives, interfaces). As a result, we have a few different shapes for messages:

1. Void Message - No value is returned, but a message still needs to be generated so the invoked procedure will get ran on the target capsule.
2. Future - A `java.util.concurrent.Future` is created, this is used in procedures that are explicitly blocked (`@Block`), explicitly futurized (`@Future`) or return any value that cannot be extended.
3. Duck Future - An object which extends the wrapped return value is returned to the invoker.

