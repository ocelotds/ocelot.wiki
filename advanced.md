From 1.4
# Optional configuration
## minify/magnify javascript
By default javascript ocelot serves ocelot-services.js and ocelot-core.js minified  
This is usefull for preserve the band width.  
You can read them to magnify them.  
In you html page add javascript with minify option for switch mode  
``` html
    <body>
        <script src="ocelot-services.js?minify=false" type="text/javascript"></script>
        <script src="ocelot-core.js?minify=false" type="text/javascript"></script>
```

From 1.3
## configure stacktrace size sent to client
In your web project, you can specify the size of stacktrace sent on client side.  
The default value is **50**  
If you set **0** the stacktrace will be flush in backend logger.  
In deed, you can internationalize the error message easily. Show i18n section [i18n](https://github.com/hhdevelopment/ocelot/wiki/i18n).  
But for debugging, it's usefull to get the full stacktrace throwed from back-end.  
Limit the size in production environnement for preserve the cpu.  
Add section in the standard web descriptor **web.xml**  
``` xml
<context-param>
	<param-name>ocelot.stacktrace.length</param-name>
	<param-value>50</param-value>
</context-param>
```

From 1.3
## Launch services at document loading
Understand that ocelot framework is completly asynchronous.  
So if you try to call server before the connection is etablished, there will be probably a problem.  
For fix this problem (not really one) the ocelotController have a method for add handlers for when the connection is ready.  
It's particulary usefull for javascript testing for exemple with [Qunit](http://qunitjs.com/)
``` javascript
ocelotController.addOpenEventListener(function(event) {
	QUnit.test("Test MyService", function (assert) {
		var done = assert.async();
		var srv = new MyService();
		var token = srv.getMessage(5);
		token.success = function (msg) {
			assert.equal(msg, "expected");
			done();
		};
	};
}
```



