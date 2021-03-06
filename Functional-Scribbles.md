#### what is functional interface?
* An interface with single abstract method.
* Example:
```
  public interface Func<A,B>{
    public <B> func(<A>);
}
```
* There are builtin functional interfaces available as well, 