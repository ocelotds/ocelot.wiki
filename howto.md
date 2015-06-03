## How to use : 
### Dependencies
Add _ocelot-web_ dependency in your maven web project

```xml
  <dependency>
      <groupId>fr.hhdev</groupId>
      <artifactId>ocelot-web</artifactId>
      <version>${ocelot.version}</version>
  </dependency>
```
For EAR Package \\
Add _ocelot-core_ dependency in your maven ejb module project

```xml
  <dependency>
      <groupId>fr.hhdev</groupId>
      <artifactId>ocelot-core</artifactId>
      <version>${ocelot.version}</version>
  </dependency>
```

### Annotate classe service
Declare service as accesible from javasccript front end
```java
@Stateless
@DataService(resolverid = Constants.Resolver.EJB)
public class TestEJBService {
```

### If you need services be cached on client annotate method
```java
@Stateless
@DataService(resolverid = Constants.Resolver.EJB)
public class TestEJBService {
   String getMessage(int i) {...}
   @JsCacheResult(minute=2)
   String getMessageCached() {...} // this servicewill be cached during 2 minute on the client
}
```

Compilation generate javascript stub by introspection of annotated classes

### Add Framework to html
Add core and generated services in html page (those scripts are provided by ocelot servlets)

```html
	<body>
		<script src="ocelot-services.js" type="text/javascript"></script>
		<script src="ocelot-core.js" type="text/javascript"></script>
```

### Use it
Use services directly in your code

```javascript
var srv = new TestEJBService();
var token = srv.getMessage(Math.floor(Math.random()*10));
token.onResult = function (evt) {
  doSomethingWithMsg(evt.result);
};
// or
token.success = function (msg) {
  doSomethingWithMsg(msg); // string message
};
// and
token.onFault = function (evt) {
	var fault = evt.fault;
	alert(fault.message + "\n" + fault.classname + "\n" + fault.stacktrace.join('\n'));
};
// or
token.fail = function (fault) {
	alert(fault.message + "\n" + fault.classname + "\n" + fault.stacktrace.join('\n'));
};
```

### Notifications 
Message Driven bean features, can be used to implement a chat for example or notify something to the client.

#### create MDB
In javascript, create an instance of MDB

```javascript
var mdb = new Mdb("mytopic"); // This MDB listen topic "mytopic"
mdb.onMessage = function (msg) {
   doSomethingWithMsg(msg); // string message
};
mdb.subscribe();
```

#### publish message
In java, publish message to all subcriber clients
```java
	@Inject
	@MessageEvent
	Event<MessageToClient> wsEvent;

	public void publish() {
		MessageToClient messageToClient = new MessageToClient();
		messageToClient.setId("mytopic");
		messageToClient.setResult("Message From server");
		wsEvent.fire(messageToClient);
	}
```
