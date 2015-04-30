## Use with EJB
It's with CDI utilisation the best way to use Ocelot, but you have to deploy your project in Full JEE server like glassfish.

You have just annotate EJB that you like expose to the client.
```java
@Stateless
@DataService(resolverid = Constants.Resolver.EJB)
public class TestEJBService {
  public Result exposedMethodToGetResult(Arg1 arg1, Arg2 arg2, Collection<Arg3> args3) {
     ...
  }
  @TransientDataService
  public void unexposedMethod() {
     ...
  }
}
```
When you will buil your project, a spi extension will generate stub in javascipt.  
Like it, just call the EJB from client like it :  
```javascript
var srv = new TestEJBService();
var token = srv.getMessage(Math.floor(Math.random()*10));
token.onResult = function (msg) {
  doSomethingWithMsg(msg); // string message
};
token.onFault = function (fault) {
	alert(fault.message + "\n" + fault.classname + "\n" + fault.stacktrace.join('\n'));
};
```