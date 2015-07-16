#[Glassfish 4](https://glassfish.java.net/)
##Overview
GlassFish Server Open Source Edition is a Java EE compatible application server that is developed by Oracle and the GlassFish community using an open source license. The Java EE Reference Implementation is a subset of GlassFish, and therefore the GlassFish roadmap is closely tied to Java EE releases. GlassFish Server is typically released with support for the latest Java EE platform release shortly when the platform has been released, well ahead of other application server implementations.

For early adopters of Java EE releases, GlassFish Server is an ideal way to learn the latest Java EE features and build applications using them, and to then to put those applications into production on GlassFish as well. The Java EE 7 SDK includes GlassFish Server 4.0, documentation, tutorials, and samples, and is the recommended way to learn Java EE 7.

Glassfish is the easiest way to use Ocelot, cause everything is in glassfish with lastest reference implementation. Also, just add ocelot dependencies, and use it.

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
