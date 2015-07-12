## How to use : 
### Dependencies
#### For WAR Package
Add _ocelot-web_ dependency in your maven web project
```xml
  <dependency>
      <groupId>fr.hhdev</groupId>
      <artifactId>ocelot-web</artifactId>
      <version>${ocelot.version}</version>
  </dependency>
```
#### For EAR Package ##
Add _ocelot-core_ dependency in your maven ejb module project
```xml
  <dependency>
      <groupId>fr.hhdev</groupId>
      <artifactId>ocelot-core</artifactId>
      <version>${ocelot.version}</version>
  </dependency>
```
Add _ocelot-web_ dependency in your maven web module project
```xml
  <dependency>
      <groupId>fr.hhdev</groupId>
      <artifactId>ocelot-web</artifactId>
      <version>${ocelot.version}</version>
  </dependency>
```
_Don't add anything else in ear pom.xml_ (except your own dependencies). Add ocelot only in ejb.jar modules and web.war module, only one web module.

### beans.xml
In all modules, web and ejb add bean.xml.

But becarefull, don't add attribute _bean-discovery-mode="annotated"_  
Your beans.xml should be like this : 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://xmlns.jcp.org/xml/ns/javaee"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/beans_1_1.xsd">
</beans>
```

In web module add beans.xml in src/main/webapp/WEB-INF

In ejb module add beans.xml in src/main/resources/META-INF

### Annotate classe service
Declare service as accesible from javascript front end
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
   String getMessageCached() {...} // this service will be cached during 2 minute on the client
}
```
### For remove cache from front-end just call method annotated with cache method information
```java
@Stateless
@DataService(resolverid = Constants.Resolver.EJB)
public class TestEJBService {
   String getMessage(int i) {...}
   @JsCacheResult(minute=2)
   String getMessageCached() {...} // this service will be cached during 2 minute on the client
   @JsCacheRemove(cls = TestEJBService.class, methodName = "getMessageCached")
   String addMessage(String newEntry) {...} // this service will remove the cache on all client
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
token.addEventListener("result", function (evt) {
  doSomethingWithMsg(evt.result);
});
// or
token.success = function (msg) {
  doSomethingWithMsg(msg); // string message
};
```
```javascript
// and
token.onFault = function (evt) {
	var fault = evt.fault;
	alert(fault.message + "\n" + fault.classname + "\n" + fault.stacktrace.join('\n'));
};
// or
token.addEventListener("fault", function (evt) {
	var fault = evt.fault;
	alert(fault.message + "\n" + fault.classname + "\n" + fault.stacktrace.join('\n'));
});
// or
token.fail = function (fault) {
	alert(fault.message + "\n" + fault.classname + "\n" + fault.stacktrace.join('\n'));
};
```

### Notifications 
Message Driven bean features, can be used to implement a chat for example or notify something to the client.

#### create TopicConsumer
In javascript, create an instance of TopicConsumer

```javascript
var mdb = new TopicConsumer("mytopic"); // This MDB listen topic "mytopic"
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
