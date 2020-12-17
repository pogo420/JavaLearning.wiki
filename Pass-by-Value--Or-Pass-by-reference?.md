Pointers:
* In java we detail with object references not raw objects.
* when we send an object via function call or constructor call value of reference is passed.
* In other side if object is modified with the same reference value, changes are propagated. 

`Obj a = new Obj();
my_method(a); // change logic 
a.isChanged() // true 
`

It’s pass by value because we are passing _reference as value._