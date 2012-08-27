Since a GWT application usually deals with a backend server, you may be interested in using Guice to manage your server side components, like RPC services.

**gwt-test-utils** comes with some classes to allow you to test your entire GWT + Guice stack very easily.

## How to use

```java
@GwtModule("com.googlecode.gwt.test.sample.GuiceSample")
public class GuiceSampleTest extends GwtGuiceTest {

  @Inject
  private MyService myService;  
  
  // your test methods go here...
}
```

1. First, extend `GwtGuiceTest`, the base class for test with Guice.
2. Like with `GwtTest`, you have to set the module under test with the `@GwtModule` annotation.
3. *That's it !* 

Your `GwtGuiceTest` subclasses can be injected with `@Inject` members, and hold a reference to the used `Injector` through the `GwtGuiceTest.getInjector()` protected method.<br/>
Also note that your RPC servlets will automatically be binded to their corresponding `RemoteService` interfaces !

If you want to write a [CSV test scenario](Writing-csv-scenarios) which should be integrated with Guice, just extend `GwtGuiceCsvTest` instead of `GwtGuiceTest` :-) 

_You can fork [sample-guice](https://github.com/gwt-test-utils/gwt-test-utils-samples/tree/master/sample-guice) and [sample-guice-csv](https://github.com/gwt-test-utils/gwt-test-utils-samples/tree/master/sample-guice-csv) projects to see complete GWT + Guice applications and how to test them using **gwt-test-utils**._

## Overriding default behaviour

TODO