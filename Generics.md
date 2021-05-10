## Generics
* A generalized type feature.
* We can create a generic class, Method, Variables and interfaces.
* Using objects we can get error at runtime, with generics we can fix it dung compile time.(Type mismatch issues)

```
class Sample<T> {
    T val1;
    public static <T> void sampleMethod(T value){
        s.o.p(value);
}
}
```
* To call a generic static method: `Sample.<T>sampleMethod(val)`

## Use of wildcards
* Wildcards in java generics are specified by question mark: `?`
* Wildcards means unknown class.
* We can bound the unknown class to range of classes. To avoid runtime exceptions.
* Upper bound: `<? extends T>` implies unknown class must be a subclass of T.
* Lower bound: `<? super T>` implies unknown class must be a superclass of T or T must extend the unknown class.
* Un bounded: `<?>` implies unknown class can be anything.

 