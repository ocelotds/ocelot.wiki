Doens't work actually, miss AfterBeanDiscovery in javaee-api-6.0-6.jar

#[Apache TomEE](http://tomee.apache.org/apache-tomee.html)
##Overview
Apache TomEE, pronounced "Tommy", is an all-Apache Java EE 6 Web Profile certified stack where Apache Tomcat is top dog. Apache TomEE is assembled from a vanilla Apache Tomcat zip file. We start with Apache Tomcat, add our jars and zip up the rest. The result is Tomcat with added EE features - TomEE.

##Dependencies
Ocelot Framework use massively cdi. So ocelot need cdi implementation for worked.  
TomEE use [OpenWebBeans](http://openwebbeans.apache.org/index.html) implementation, great...  
However we have to add json-p api and implementation. 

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
  <dependency>
      <groupId>javax.json</groupId>
      <artifactId>javax.json-api</artifactId>
      <version>1.0</version>
  </dependency>
  <dependency>
      <groupId>org.glassfish</groupId>
      <artifactId>javax.json</artifactId>
      <version>1.0.4</version>
  </dependency>
```
##Configuration
Nothing... :-)

