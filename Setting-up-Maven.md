First you'll need to check out the repository and run

```
gradle clean install
```

There are separate dependencies depending on which reporter you would like to use.

**HTTP Reporter**
```xml
<dependency>
   <groupId>com.viridiansoftware.metrics</groupId>
   <artifactId>metrics-elasticsearch-http</artifactId>
   <version>1.0.0</version>
</dependency>
```

**Transport Reporter**
```xml
<dependency>
   <groupId>com.viridiansoftware.metrics</groupId>
   <artifactId>metrics-elasticsearch-transport</artifactId>
   <version>1.0.0</version>
</dependency>
```