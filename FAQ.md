#### Thumb rule to make sure gwt-test-util is working fine.
**Scenario:**  You are first time onboarding this framework or working in new workspace and you find running test case is throwing exception like _java.lang.NoClassDefFoundError: com/google/gwt/dev/javac/rebind/RebindCache._

**Solution:**  Create a sample GWT project and gwt test your sample class.  If it works fine, you may want to run tests in actual project by setting the classpath to its bare minimum.

#### I get a `java.lang.UnsatisfiedLinkError` when launching my tests. What can I do ?

This exception will be thrown whenever you use a widget fonctionnality which call a native JSNI method the framework does not patch yet for the standard JVM.<br/>
If the widget is custom (e.g. not in GWT standard API), you will have to [write your own Patcher class](Writing-custom-Patchers) to simulate your component behaviour in any standard JVM.<br/>
Otherwise, make sure you are using the lastest version of **gwt-test-utils**. If you are already up-to-date, please [report an issue](https://github.com/gwt-test-utils/gwt-test-utils/issues) !