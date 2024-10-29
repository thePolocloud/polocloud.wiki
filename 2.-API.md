### Repositories
You need one of this repositories:

Maven
```xml
<repository>
   <id>polocloud</id>
   <url>https://s01.oss.sonatype.org/content/repositories/snapshots/</url>
</repository>
```

Gradle
```groovy
maven { url 'https://s01.oss.sonatype.org/content/repositories/snapshots/' } 
```

Gradle Kotlin DSL
```kotlin
maven ("https://s01.oss.sonatype.org/content/repositories/snapshots/") 
```

### Dependencies
Maven
```xml
<dependency>
  <groupId>dev.httpmarco.polocloud</groupId>
  <artifactId>api</artifactId> <!-- You can also use: instance, plugin, runner, base -->
  <version>1.0.8-SNAPSHOT</version>
</dependency>
```

Gradle
```groovy
implementation 'dev.httpmarco.polocloud:api:1.0.8-SNAPSHOT'
```

Gradle Kotlin DSL
```kotlin
implementation("dev.httpmarco.polocloud:api:1.0.8-SNAPSHOT")
```

