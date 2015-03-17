First you'll need to add your Maven repository to your build.gradle.

```groovy
repositories {
   mavenLocal()
   mavenCentral()
   maven { url "http://viridiansoftware.com/maven/content/repositories/releases/" }
}
```

There are separate dependencies depending on which reporter you would like to use.

**HTTP Reporter**
```groovy
compile 'com.viridiansoftware.metrics:metrics-elasticsearch-http:1.0.0'
```

**Transport Reporter**
```groovy
compile 'com.viridiansoftware.metrics:metrics-elasticsearch-transport:1.0.0'
```