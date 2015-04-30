## Use with CDI
It's the easiest way to use Ocelot, if you use a Full JEE server like glassfish, but you can use a servlet container like Tomcat, but there will be probably lot of configuration.

You have just annotate CDI BEan that you like expose to the client.
```java
@DataService(resolverid = Constants.Resolver.CDI)
public class TestCDIService {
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
var srv = new TestCDIService();
var token = srv.getMessage(Math.floor(Math.random()*10));
token.onResult = function (result) {
  doSomethingWithMsg(result); // payload
};
token.onFault = function (fault) {
	alert(fault.message + "\n" + fault.classname + "\n" + fault.stacktrace.join('\n'));
};
```