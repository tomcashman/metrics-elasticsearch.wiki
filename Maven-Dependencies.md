First you'll need to add our Maven repository to your pom.xml

```xml
<repositories>
	<repository>
		<id>viridansoftware</id>
		<name>Viridian Software repository</name>
		<url>http://viridiansoftware.com/maven/content/repositories/releases/</url>
	</repository>
</repositories>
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