# Notifications 
Message Driven bean features, can be used to implement a mecanism for push message from server to a client.
For exemple a chat or notify something to the client.

## Create TopicConsumer on front-end (javascript)
In javascript, create an instance of TopicConsumer

```javascript
var mdb = new TopicConsumer("mytopic"); // This MDB listen topic "mytopic"
mdb.onMessage = function (msg) {
   doSomethingWithMsg(msg); // string message
};
mdb.subscribe();
```

## publish message from java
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
