[google-gin](http://code.google.com/p/google-gin/) provides an easy way to do dependency injection in GWT client code, through its `com.google.gwt.inject.client.Ginjector` class.

To enable **gwt-test-utils** to instanciate your custom Ginjectors, all you need to do is to register a `GInjectorCreateHandler` during your test configuration.

It could be done this way :

```java
@GwtModule("com.googlecode.gwt.test.sample.GINSample")
public MyGinTest extends GwtTest { 

  @Before
  public void setupGIN() {
    addGwtCreateHandler(new GInjectorCreateHandler());
  }
}
```

**That's it !** `GInjectorCreateHandler` will be able to handle your `GinModules` configuration without anything else :-)