## Use frontend cache features
Ocelot allow simple cache on front end

You have just annotate method that you like cache to the client.
```java
@DataService(id = ...)
public class TestService {
  @JsCacheResult(minute=2)
  public Result methodCached(Arg1 arg1, Arg2 arg2, Collection<Arg3> args3) {
     // the result of this methode will be cached on the client
     ...
  }
}
```
