## Three Dimensions for Analyzing a Procedure ##

- *duckability*: Whether the procedure's return type can be ducked or whether it has already been ducked. (There are three cases.)
- *annotation*: Whether a procedure has been annotated with `@Future`, `@Blocks` `@Duck`, or none of the above.
- *returnTypeKind*: Whether a procedure's return type is a normal object, void, an array, or a primitive.

## Tables Enumerating Cases in These Three Dimensions ##

The three dimensions above affect various parts of the code generation. Importantly, they affect what kind of message a procedure wrapper is going to send to a capsule, either a simple message (S), an explicit future (F), or a duck future (D). Additionally, depending on the above dimensions, the procedure wrapper itself might either block (b) waiting for the invoked procedure to finish, or it might be unblocked (u). Other cases (Err) have been identified which cannot or should not occur. In the `ducked` table, `*` is used to signify that some special pre-made duck type should be used.

**Unduckable:** The procedure's return type cannot be ducked.

|           | None    | Future | Blocks | Duck  |
| --------- | ------- | ------ | ------ | ----- |
| Normal    | b F     | u F    | b F    | Err   |
| Void      | u S     | u F    | b F    | Err   |
| Array     | b F     | u F    | b F    | Err   |
| Primitive | b F     | u F    | b F    | Err   |



**Duckable:** The procedure's return type can be ducked.

|           | None    | Future | Blocks | Duck  |
| --------- | ------- | ------ | ------ | ----- |
| Normal    | u D     | u F    | b F    | u D   |
| Void      | u S     | u F    | b F    | Err   |
| Array     | Err     | Err    | Err    | Err   |
| Primitive | Err     | Err    | Err    | Err   |


**Ducked:** The procedure's return type has already been ducked (e.g. `org.paninij.lang.String`).

|           | None    | Future | Blocks | Duck  |
| --------- | ------- | ------ | ------ | ----- |
| Normal    | u *     | Err    | b *    | u *   |
| Void      | Err     | Err    | Err    | Err   |
| Array     | Err     | Err    | Err    | Err   |
| Primitive | Err     | Err    | Err    | Err   |

## Definitions
### Duckable

1. Is fully extendable (This excludes: final classes, classes with final methods, interfaces, primitives, arrays, and classes without a no-arg constructor (see #46))
2. Can delegate to every method (This excludes: Classes in java or javax package when they have package-protected methods)
3. Fields cannot be accessed outside of an instanced class (This excludes static methods on a class which access it's protected/private variables, any class with public or protected variables.)
