Java Streams:
* Aids functional programming and asynchronous processing.
* Its not a data structure it just processes data. 
* We can use stream processing with arrays, collections and I/O. 
* Streams have intermediate operations:
    * filter
    * map
* Terminal operations in stream:
    * collect
    * forEach

Examples:
```
        List<Integer> a = Arrays.asList(1,4,5,6,8,9);
        List<Integer> out;

        a.stream().map(x->x+1).forEach(x-> System.out.println(x));
        out = a.stream().map(x->x+2).filter(x->x%2!=0).collect(Collectors.toList());
        System.out.println(out);
```