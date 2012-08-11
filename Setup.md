## Getting gwt-test-utils

#### With Maven

Simply add the following dependency :

```
  <dependency>
    <groupId>com.googlecode.gwt-test-utils</groupId>
    <artifactId>gwt-test-utils</artifactId>
    <version>X</version>
  </dependency>
```

Some other modules are available, listed here by theirs artifactId :

 * **gwt-test-utils-csv** : use this module if you want [to write complex test scenario easily](http://code.google.com/p/gwt-test-utils/wiki/HowToWriteCsvScenario).
 * **gwt-test-utils-gxt2** : use this module if you want to test UI designed with the popular [GXT 2.x](http://www.sencha.com/products/gxt/) librairy.

 _Note : GXT 3.0 support is not ready yet, but will come soon !_

Note that those artifact all directly depend on **gwt-test-utils-X** core. You could add them all if your project needs it. However, **you should always use the same version** when combining them in a single project.

##### Snapshots configuration

_gwt-test-utils_ snapshot versions are hosted on Sonatype OSS Maven repository. 
If you need to use of them, you'll have to add the following repository : 

```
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

#### Without Maven 

All artifacts are available in the [Download section](http://code.google.com/p/gwt-test-utils/downloads/list).

The framework requiers some third-party librairies you should add to your project test classpath :

##### gwt-test-utils :

 * gwt-user-2.0.1+.jar
 * gwt-servlet-2.0.1+.jar
 * *gwt-dev-2.0.1+.jar*
 * javassist-3.12+.jar
 * junit-4.5+.jar
 * paranamer-2.0+.jar
 * javaparser-1.0.8+.jar
 * slf4j-api-1.6+.jar (with the adapter of your choice)
 * jackson-core-asl-1.9.1+.jar if you use  {{{com.google.gwt.json}}} API

If you are interested in using a java mocking framework, _gwt-test-utils_ has been tested with :

 * easymock-3.0.jar
 * mockito-core-1.8.5.jar

If you are interested in testing a GWT + Spring application with _gwt-test-utils_, you'll need to add **spring-test-2.5+** and all its related dependencies in your test classpath.

Or, if it's the Guice feature you're interested in, you'll need

 * guice-3.0.jar
 * guice-servlet-3.0.jar

##### gwt-test-utils-csv :

Same dependencies as _gwt-test-utils_ module  plus :

 * antlr-runtime-3.1.1.jar


##### gwt-test-utils-gxt2 :

Same dependencies as _gwt-test-utils_ module plus :

 * gxt-2.2.x.jar



## Configure gwt-test-utils

### General project configuration

_gwt_test_utils_ **requiers** a `META-INF/gwt-test-utils.properties` configuration file in your project test classpath.

You'll have to declare in this file all modules you want to test : 

```
com.example.mywebapp.YourModule1 = gwt-module
com.example.mywebapp.YourModule2 = gwt-module
```

Each module declared here will be parsed by gwt-test-utils to build the set of classes which will be compiled in JavaScript and operated some magic modifications on them.

Note that you won't have to declare modules which are inherited by the module you've declared in _gwt-test-utils.properties_ file. 
So, if `YourModule2` was inheriting `YourModule1`, it would be useless to declare `YourModule1` in your configuration file.

### Test classes configuration

With _gwt-test-utils_, your test classes should look like this :

```
@GwtModule("com.example.mywebapp.YourModule1")
public abstract class GwtTestTest extends GwtTest {
  ...
}
```
 * Test classes **must** inherits `GwtTest` or one of its subclasses instead of the standard `GWTTestCase`.
                       
 * Test classes **must** be annoted with `GwtModule`to tell _gwt-test-utils_ which module is under test in the current test class. **Be carefull to use a module you've declared in your META-INF/gwt-test-utils.properties** with the `gwt-module` key/value pair. Otherwise, an exception would be thrown.


= Running your tests = 

_gwt_test_utils_ tests are standard JUnit tests :-)

But, since it can be memory expensive (to test GWT in a simple JVM has a cost ;-)), you may have to increase the memory available.

== Under Eclipse == 

Just open a new JUnit Run configuration, and specify in the "JVM Arguments" text area the amount of memory you'll need for your tests. For example :

{{{
-Xmx512M -XX:MaxPermSize=128M
}}}


== With Maven ==

In your project {{{pom.xml}}}, configure the [http://maven.apache.org/plugins/maven-surefire-plugin/ maven-surefire-plugin] to increase the amount of memory available :

{{{
<plugins>
   ...
   <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-surefire-plugin</artifactId>
      <configuration>
         <argLine>-Xmx512M -XX:MaxPermSize=128M</argLine>
      </configuration>
   </plugin>
   ...
</plugins>
}}}