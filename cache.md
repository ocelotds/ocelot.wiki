## Use frontend cache features
Ocelot allow simple cache on front end

### Add Result to javascript Cache
You have just annotate method that you like cache to the client.
```java
package test;
@DataService(resolver = ...)
public class TestService {
  @JsCacheResult(minute=2, keys={"a.id"})
  public Result methodCached(A a, B b, Collection<C> cs) {
     // the result of this methode will be cached on the client.
     // The key entry is the footprint of test.TestService.methodCached(a.getId())
     ...
  }
}
```
#### JsCacheResult
```java
/**
 * Define where should be store the result
 * NONE The result will not be store in cache
 * BROWSER The result should be store in browser storage (localStorage)
 * SESSION The result should be store in session storage (sessionStorage)
 */
int year() default 0;
int month() default 0;
int day() default 0;
int hour() default 0;
int minute() default 0;
int second() default 0;
int millisecond() default 0;
/**
 * Rules for parameters about key for cache, separate by coma<br>
 * The order is important<br>
 * use json notation.<br>
 * '*' : use all arguments in calculating cache key<br>
 * 'obj.id' : mean that for compute the key the value of id from argument named obj will be used.<br>
 * Exemple {"i", "u.id", "f.name"}
 * finally if you set nothing that means that you want to remove all result of this method without considering arguments
 * @return set of used keys ordered
 */
String[] keys() default {"*"};
```

### Remove Result to javascript Cache
Add a result in cache is easy, but sometime you want to remove cache entry before the limit date.
```java
@DataService(resolver = ...)
public class TestService {
  @JsCacheRemove(cls=TestService.class, methodName="methodCached", keys={"a.id"})
  public void doSomethingAndRemoveCache(Z z, A a) {
     // After the success of this method all cache where the entry key is footprint of 
     // test.TestService.methodCached(a.getId()) will be remove on all clients connected.
     ...
  }
}
```

### Remove All Results in specific javascript Cache
Add a result in cache is easy, but sometime you want to remove cache entry before the limit date.
```java
@DataService(resolver = ...)
public class TestService {
  @JsCacheRemoveAll()
  public void doSomethingAndRemoveCache(Z z, A a) {
     // After the success of this method all cache in BROWSER will be clear
     ...
  }
}
```
