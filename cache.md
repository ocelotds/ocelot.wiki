## Use frontend cache features
Ocelot allow simple cache on front end

### Add Result to javascript Cache
You have just annotate method that you like cache to the client.
```java
package test;
@DataService(id = ...)
public class TestService {
  @JsCacheResult(store=JsCacheResult.Store.BROWSER, minute=2, keys={"a.id"})
  public Result methodCached(A a, B b, Collection<C> cs) {
     // the result of this methode will be cached on the client.
     // The key entry is the footprint of test.TestService.methodCached(a.getId())
     ...
  }
}
```
### Remove Result to javascript Cache
Add a result in cache is easy, but sometime you want to remove cache entry before the limit date.
```java
@DataService(id = ...)
public class TestService {
  @JsCacheRemove(cls=TestService.class, methodName="methodCached", keys={"a.id"})
  public void doSomethingAndRemoveCache(Z z, A a) {
     // After the success of this method all cache where the entry key is footprint of 
     // test.TestService.methodCached(a.getId()) will be remove on all clients connected.
     ...
  }
}
```
