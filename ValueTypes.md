Pointers:
* They are immutable classes.
* obj1.equals(obj2) is true when values of obj1 and obj2 will be save.
* Dependency `autovalue` helps us with this.
* Define a abstract class and annotate, it will generate remaining code base.

```
@AutoValue
public abstract class AutoCheck{
   abstract String getName();
   abstract String getId();

   static AutoCheck(String id, String name){
       return new AutoValue_AutoCheck(id, name);
   }
}
```

* We can use builder with `autovalue` as well.
```
@AutoValue
public abstract class AutoCheck{
   abstract String getName();
   abstract String getId();
   
   @AutoValue.Builder
   public abstract static class Builder{
     // defining builder
      abstract Builder setName(String val);
      abstract Builder setId(String val);
      abstract AutoCheck build();
   }

   public static Builder builder(){
       // return builder object
       return new AutoValue_AutoCheck.Builder();      
   }

}
```
