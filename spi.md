## SPI, extends Ocelot
How to extends Ocelot.

In case or defaults resolver doen't access to your service.

Create librairie include implementations of DataServiceResolver

 - Dependency : 
```xml
  <dependency>
      <groupId>fr.hhdev</groupId>
      <artifactId>ocelot-spi</artifactId>
      <version>${ocelot.version}</version>
  </dependency>
```
 - Class
```java
@DataServiceResolverId("MyRID")
public class MyResolver implements DataServiceResolver {

	@Override
	public Object resolveDataService(String dataService) throws DataServiceException {
	// how to get dataService implementation
	}
	@Override
	public Scope getScope(Class clazz) {
           // Scope.MANAGED : The Scope is managed by the application.
           // Scope.SESSION : The bean will be associate with the client session.
    	   return Scope.MANAGED;
	}
```
And on the services 
```java
@DataService(resolverid = "MyRID")
public class MyService {
```