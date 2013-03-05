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

## Integration with Jukito

[Jukito](https://code.google.com/p/jukito/) is an awesome way to bring Guice / GIN support in your  tests. Thank to [Przemek Galazka](https://github.com/przemekgalazka), it is available in **gwt-test-utils** to !

 * You'll need to add the jukito jar in your classpath.
 * Then, just use the `JukitoGwtTestRunner` class runner like that :


```java
@RunWith(JukitoGwtTestRunner.class)
@GwtModule("com.googlecode.gwt.test.sample.GINSample")
@RunWith(JukitoGwtTestRunner.class)
public class MyJukitoGwtTest extends GwtTest {

   public static class Module extends JukitoModule {

      @Override
      protected void configureTest() {
      }

      @Provides
      @Real
      IsSuperButton realButton() {
         return new SupperButtonImpl();
      }

   }

   @Inject
   IsSuperButton someMockButton;

   @Test
   public void shouldInjectBoundImplementation(@Real
   IsSuperButton someRealButton) throws Exception {
      assertThat(someRealButton, instanceOf(SupperButtonImpl.class));
   }
}
```