## Use frontend cache features
Ocelot allow simple cache on front end

### Add Result to javascript Cache
You have just annotate method that you like cache to the client.
```java
package test;
@DataService(id = ...)
public class TestService {
  @JsCacheResult(minute=2, keys={"arg1.id"})
  public Result methodCached(Arg1 arg1, Arg2 arg2, Collection<Arg3> args3) {
     // the result of this methode will be cached on the client.
     // The key entry is the footprint of test.TestService.methodCached(arg1.getId())
     ...
  }
}
```
### Remove Result to javascript Cache
Add a result in cache is easy, but sometime you want to remove cache entry before the limit date.
```java
@DataService(id = ...)
public class TestService {
  @JsCacheRemove(cls=TestService.class, methodName="methodCached", keys={"arg1.id"})
  public void doSomethingAndRemoveCache(Arg1 arg0, Arg1 arg1) {
     // After the success of this method all cache where the entry key is footprint of 
     // test.TestService.methodCached(arg1.getId()) will be remove on all clients connected.
     ...
  }
}
```
