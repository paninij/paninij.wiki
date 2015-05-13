# Introduction

Futures are surrogates/placeholders which control access to the result of a capsule's procedure by wrapping it. These proxies are enablers of distributed or lazy evaluation (wait-by-necessity).

Ideally, these futures will be transparent. End users should not need to worry about when the futures get resolved (when the wrapped result is fully calculated). Duck Futures can be treated as if they are the object which they are wrapping.

Java, by design, is not easily coerced into duck typing because it is statically typed. 

# Goals

### Asynchronous

Duck Futures should not block unless necessary. Some ducks would not block at all, as their result may never be used until it the future is already resolved.

### By definition, Invisible to the user.

The implementation of `java.util.concurrent` library defines a duck future interface as follows:
```java
public interface Future<V> {
    V get();
    V get(long timeout, TimeUnit unit);
}
```
This is not invisible. This requires the user to explicitly call `get()` to retrieve the result. Duck Futures should be implicitly retrieved. These ducks will never be truly invisible

# Current Implementation of Duck Futures

In the current version of `@PaniniJ`, Duck Futures _extend_ the class of the object that they're wrapping. These duck futures then get pushed on to the capsule stack for resolving.

## Issues with the current implementation

Duck Futures _extend_ the class of the object that they're wrapping. This introduces many issues up front. 

* `final` classes cannot be extended (Thus preventing polymorphism)
* `final` methods cannot be overridden (Thus preventing polymorphism)
* Primitives cannot be overridden (Thus preventing polymorphism)
* Access to public fields on a transparent future cannot be blocked when necessary

# Potential Solutions

## Inheritance

Interfaces inherently solve all of the issues listed above by completely getting rid of the option. 

* Interfaces cannot be final
* Interface methods cannot be final
* Interface methods are implicitly declared public
* Interfaces cannot contain fields (or they are declared constant)

However, this introduces high constraints, which make it extremely difficult to program in:

* The wrapped result must be of a class which implements an interface
* Any methods invoked on the future must be defined in an interface
* All procedures must return interfaces

These interfaces could be used within a future via `java.lang.reflect.Proxy` and `java.lang.reflect.InvocationHandler`.

## Project Lombok

[Project Lombok](https://projectlombok.org/) is an annotation processor which specifically targets the `javac` and `eclipse` compilers - arguably the two most widely used java compilers. Project Lombok uses annotations to edit and add to the AST of the annotated code. Some examples of this in Project Lombok is automatically creating getters and setters, which are not present in the source code.

Project Lombok is not appealing to us on the outside. However, the source of Project Lombok may provies a way to hook in to the AST through annotations (for example, hooking in to `org.eclipse.jdt.core.dom.AST` and `com.sun.tools.javac.tree`).

If this route is to be taken, then `@PaniniJ` would now only target those specific compilers, and would be tied to versions of those compilers.


