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
## Scope managements
####For CDI, all scopes are managed by types of CDI
There are 4 main types of Scope with CDI :  
- ApplicationScoped
- SessionScoped
- RequestScoped
- ConversationScoped

****This 4 scopes have no impact in ocelot, use annotation following.

And 2 pseudos scopes
- Singleton
- Dependent

Ocelot manage 2 types of scope :  
- Scope.MANAGED (default)
- Scope.SESSION

Ocelot Scope doesn't impact effective scope for CDI Bean, scope of Bean is used.

Results :  
- Singleton + MANAGED = APPLICATION Scope
- Singleton + SESSION = APPLICATION Scope
- Dependent + MANAGED = SESSION Scope
- Dependent + SESSION = SESSIONScope
- NONE + MANAGED = REQUEST Scope
- NONE + SESSION = REQUEST Scope
