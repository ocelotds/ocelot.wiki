#[Wildfly 9](http://wildfly.org/)
##Overview
WildFly is a flexible, lightweight, managed application runtime that helps you build amazing applications.  

Wildfly, like glassfish is the easiest way to use Ocelot, cause everything usefull for ocelot is in wildfly. Also, just add ocelot dependencies, and use it.

##Dependencies
###JAR Module
```xml
  <!-- IN EJB MODULE -->
  <dependency>
      <groupId>fr.hhdev</groupId>
      <artifactId>ocelot-core</artifactId>
      <version>${ocelot.version}</version>
  </dependency>
```

###WAR Module
```xml
  <!-- IN WEB MODULE -->
  <dependency>
      <groupId>fr.hhdev</groupId>
      <artifactId>ocelot-web</artifactId>
      <version>${ocelot.version}</version>
  </dependency>
```
##Configuration
Nothing... :-)
