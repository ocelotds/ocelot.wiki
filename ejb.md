## Use with EJB
It's the best way to use Ocelot, but you have to deploy your project in Full Java EE server like glassfish.

You have just annotate EJB that you like expose to the client.
```java
@Stateless
@DataService(id = Constants.Resolver.EJB)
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
token.onResult = function (result) {
  doSomethingWithMsg(result); // payload
};
token.onFault = function (fault) {
	alert(fault.message + "\n" + fault.classname + "\n" + fault.stacktrace.join('\n'));
};
```

## Scope managements
####For EJB, all scopes are managed by types of EJB
There are 3 EJB main types :  
- Stateless
- Stateful
- Singleton  

Ocelot manage 2 types of scope :  
- Scope.MANAGED (default)
- Scope.SESSION

Ocelot Scope doesn't impact effective scope for EJB, scope of EJB is used.
Results :  
- Stateless + MANAGED = REQUEST Scope
- Stateless + SESSION = REQUEST Scope
- Stateful + SESSION = SESSION Scope
- Stateful + MANAGED = SESSION Scope
- Singleton + MANAGED = APPLICATION Scope
- Singleton + SESSION = APPLICATION Scope

###highlight
For Stateless bean, don't stocke anything inside the EJB, cause, no garantie that an other user don't share the bean with an other, EJB is taken in a pool, not generate each time.
