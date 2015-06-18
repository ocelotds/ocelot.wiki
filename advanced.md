From 1.3
# Optional configuration
## minify javascript
In your web project, you can specify if you want minify the javascript generated.

This is usefull for preserve the band width.

The default value is **false**

Add section in the standard web descriptor **web.xml**
``` xml
<context-param>
	<param-name>ocelot.minifyjs</param-name>
	<param-value>true</param-value>
</context-param>
```
## configure stacktrace size sent to client
In your web project, you can specify the size of stacktrace sent on client side.

The default value is **50**

If you set **0** the stacktrace will be flush in backend logger

In deed, you can internationalize the error message easily. Show i18n section [i18n](https://github.com/hhdevelopment/ocelot/wiki/i18n)

But for debugging, it's usefull to get the full stacktrace throwed from back-end.

Limit the size in production environnement for preserve the cpu.

Add section in the standard web descriptor **web.xml**
``` xml
<context-param>
	<param-name>ocelot.stacktrace.length</param-name>
	<param-value>50</param-value>
</context-param>
```
