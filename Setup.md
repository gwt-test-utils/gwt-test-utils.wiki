### Using Maven

Simply add the following dependency :

```xml
  <dependency>
    <groupId>com.googlecode.gwt-test-utils</groupId>
    <artifactId>gwt-test-utils</artifactId>
    <version>X</version>
  </dependency>
```

Some other modules are available, listed here by theirs artifactId :

 * **gwt-test-utils-csv** : use this module if you want [to write complex test scenario easily](https://github.com/gwt-test-utils/gwt-test-utils/wiki/Writing-csv-scenarios).
 
Note that those artifact all directly depend on **gwt-test-utils-X** core. You could add them all if your project needs it. However, **you should always use the same version** when combining them in a single project.

##### Snapshots configuration

**gwt-test-utils** snapshot versions are hosted on Sonatype OSS Maven repository. 
If you need to use one of them, you'll have to add the following repository : 

```xml
  <repository>
    <id>sonatype-snapshots</id>
    <url>http://oss.sonatype.org/content/repositories/snapshots</url>
    <snapshots>
      <enabled>true</enabled>
    </snapshots>
    <releases>
      <enabled>false</enabled>
    </releases>
  </repository>
```

### Without Maven 

All artifacts can be downloaded manually through [Maven Central](http://repo1.maven.org/maven2/com/googlecode/gwt-test-utils/).


If you are interested in using a java mocking framework, **gwt-test-utils** has been tested with :

 * easymock-3.0+.jar
 * mockito-core-1.10.5+.jar

If you are interested in testing a GWT + Spring application with **gwt-test-utils**, you'll need to add **spring-test-2.5+** and all its related dependencies in your test classpath.



## Running your tests

**gwt-test-utils** tests are standard JUnit tests :-)

But, since simulating complex DOM structures can be memory expensive, you may have to increase the memory available.

### Under Eclipse

Just open a new JUnit Run configuration, and specify in the **_JVM Arguments_** text area the amount of memory you'll need for your tests. For example :

```
-Xmx512M -XX:MaxPermSize=128M
```


### With Maven

In your pom.xml, configure the [maven-surefire-plugin](http://maven.apache.org/plugins/maven-surefire-plugin/) to increase the amount of memory available :

```xml
  <plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <configuration>
      <argLine>-Xmx512M -XX:MaxPermSize=128M</argLine>
    </configuration>
  </plugin>
```