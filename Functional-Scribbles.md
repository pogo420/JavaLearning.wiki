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
* We use apply to run a function.
* There are builtin functional interfaces available as well, 

|Name| comments|
|---|---|
|Predicate|Takes single value and returns boolean, used in filters|
