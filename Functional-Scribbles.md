#### what is functional interface?
* An interface with single abstract method.
* Example of functional interface:
```
  public interface Func<A,B>{
    public <B> func(<A>);
}
```
* Functional interfaces acts as type for `lambda`
* Example:
`Function<Integer, Integer> incFunc = x -> x++;` 
* We use `apply` to run a function, `accept` for consumer, `test` for predicate, `get` for supplier.
* For chaining functions we use `andThen()` and predicates with `and`/`or`.
* Example: `func1.andThen(func2).andThen(func3).apply(value)`

* There are builtin functional interfaces available as well, 

|Name| comments|
|---|---|
|Predicate|Takes single value and returns boolean, used in filters|
|Function|Takes one input and returns one output|
|Consumer|Single input void return type|
|Supplier|No inputs but valid output|

* Bi -> two inputs.
* Java streams enables us better framework for filtering data.

#### Function properties:
* No state.
* No side effects.
* Higher order functions.
* Pure Function.
