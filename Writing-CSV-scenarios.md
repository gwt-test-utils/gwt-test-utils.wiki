Coding complex user use case can be boring and... complex, depending on the used Web technology. 

That's why **gwt-test-utils** comes with features to make it easy for GWT : it provides a CSV human-readable grammar to simule user browser actions and to validate results.
It also enable to connect real server backends to do real integration tests.

To start writing integration tests with the CSV grammar, you will need to add the **gwt-test-utils-csv** JAR file in the test classpath, just like explained in the [Setup](Setup) page.

## A first, basic scenario

First, let's write a combinaison of browser actions on a simple UI, with no server call.

The main ```EntryPoint``` for our simple GWT module : 

```java
public class CsvSample implements EntryPoint {

  private SampleView sampleView;

  public void onModuleLoad() {
    sampleView = new SampleView();
    RootPanel.get().add(sampleView);
  }
}
```

The added `SampleView` is exactly the same as in our [first sample](Unit-testing-basics).

To run tests, you'll need a runner class which can tell were to find CSV test files to execute and how to start the GWT UI without the GWT HostedMode. `GwtCsvTest` is the base class you'll need to extend to do so :

```java
@GwtModule("com.googlecode.gwt.test.sample.CsvSample")
@CsvDirectory(value = "functional-tests", extension = ".csv")
public class CsvSampleTest extends GwtCsvTest {

  private CsvSample app;
  
  @CsvMethod
  public void initApp() {
    app = new CsvSample();
    app.onModuleLoad();
  }
  
  @Before
  public void setup() {
    GwtFinder.registerNodeFinder("app", new NodeObjectFinder() {
      public Object find(Node node) {
        return csvRunner.getNodeValue(app, node);
      }
    });
    
    GwtFinder.registerNodeFinder("sampleView", new NodeObjectFinder() {
      public Object find(Node node) {
        return csvRunner.getNodeValue(RootPanel.get().getWidget(0), node);
      }
    });
  }
}
```

The `@CsvDirectory` class annotation tells **gwt-test-utils** where to find CSV files. In this case, all files with the extension _**.csv**_ in the project folder _'functional-tests'_ in project root directory will be loaded. The _'extension'_ property is optional and equals "**.csv**" by default.

The `initApp` method initializes the application. This method is annoted with a markup annotation : `@CsvMethod`, which tells the framework `initApp` is a fixture which can be invoked in CSV tests.

Finally, some custom `NodeObjectFinder` have been registered to the `GwtFinder` helper object described [here](Accessing-widgets). Those finders relies on the inherited `CsvRunner` instance to provide cool ways to access the UI components.

As for standard **GwtTest**, a `META-INF/gwt-test-utils.properties` file is required in the test classpath. It must declare all modules under test :

```
com.googlecode.gwt.test.sample.CsvSample = gwt-module
```

Now, you can write your first CSV senario which will use ```GwtCsvTest``` fixtures. Create a `functional-tests/basic-test.csv` file : 

```
A complete scenario to validate all SampleView behaviors

start

** starts the CsvSample EntryPoint
initApp

** pre-assertions
isNotVisible;/sampleView/label
assertText;*empty*;/sampleView/textBox
isNotEnabled;/sampleView/button

** actions
fillTextBox;test CSV;/sampleView/textBox
click;/sampleView/button

** assertions
isVisible;/sampleView/label
assertText;Hello test CSV;/sampleView/label
```

* First, the CSV scenario is launched with the `start` inscruction. Every line before this start would be considere as non exectuable.
* Than, the ```@CsvMethod CsvSampleTest.initApp()``` fixture is invoked to instanciate the GWT application.

Since the application is initialized, you can write your action/assertions to validate the UI behaviors. Let's explain the first line `isNotVisible;/sampleView/label` : 

* The first CSV cell desribe the action to do. Each action **must** have a corresponding `@CsvMethod` in the runned test class (or any of its superclass), which can be retrieved by name. `GwtCsvTest` provides a lot of default fixtures, such as `assertNotExist`, `assertExact` `assertText`, `isEnabled`  , `click`, `fillText` and so on.
                                                                  * 
* Other cells are the action arguments. In that case, the ```GwtCsvTest.isNotVisible(String... identifier)``` requiers the object identifier in the UI. You can read more on how to access widget [here](Accessing-widgets).

The last assertion line could have been written in may ways :

```
assertExact;Hello test CSV;/root/widget(0)/label/text
assertExact;Hello test CSV;/app/sampleView/label/text
assertExact;Hello test CSV;/sampleView/label/text
assertText;Hello test CSV;/sampleView/label
```

Those 4 lines do exactly the same thing with 3 different prefix processors :

* _**root**_ refers to the `RootPanel` itself. The corresponding `NodeObjectFinder` is registered by default in `GwtCsvTest`
 
* _**app**_ refers to the custom ```EntryPoint``` instance initialized though the `CsvSampleTest.initApp()` method. Its `NodeObjectFinder` is registered in the setup phase of the test.
        
* _**sampleView**_ refers to the ```SampleView``` instance added to the `RootPanel` in `CsvSample.onModuleLoad()`. Its `NodeObjectFinder` is registered in the setup phase of the test.

* `assertText` fixture can be used to validate `HasText.getText()` values. To validate `HasHTML.getHTML()` values, use `assertHTML`. For any other type to check, use `assertExact`.


By the way, this scenario could have been written simply with the GWT API just like we did to write [basic unit tests](Unit-testing-basics). But for more complex UI, java based scenario could quickly become a lot more verbose (by using reflection tools explicitly, etc).

## IDs based scenario

As explained [here](Accessing-widgets), XPath based synthax to retrieve objects should be used sparingly since it strongly couple your test to the implementation detail of your UI component. Changing the name of a component or adding a new component would break your introspection path and turn your test red.

Accessing your widgets by HTML ids would be safer and make your scenario simpler to read. Let's see how to modify the previous sample to rely on HTML ids.

Like explained in the [accessing widgets wiki page](Accessing-widgets), you can easily setup debug ids to widgets by using <a href="http://google-web-toolkit.googlecode.com/svn/javadoc/latest/com/google/gwt/user/client/ui/UIObject.html#ensureDebugId(java.lang.String)">UIObject.ensureDebugId()</a> from GWT.

Just modify the view class to add relevant debug ids :

```java
public class SampleView extends Composite {

  ...
  
  public SampleView() {
    initWidget(uiBinder.createAndBindUi(this));
    label.setVisible(false);
    button.setEnabled(false);
    // add a debug id
    ensureDebugId("sampleView");
  }
  
  @Override
  protected void onEnsureDebugId(String baseID) {
    button.ensureDebugId(baseID + "-button");
    label.ensureDebugId(baseID + "-label");
    textBox.ensureDebugId(baseID + "-textBox");
  }
  
  ...
}  
```

And turn on debug ids feature in your test class :

```java
@GwtModule("com.googlecode.gwt.test.sample.CsvSample")
@CsvDirectory(value = "functional-tests", extension = ".csv")
public class CsvSampleTest extends GwtCsvTest {

  ...
  
  @Override
  public boolean ensureDebugId() {
    // return true to turn debug ids on in gwt-test-utils
    return true;
  }
  
}
```

Now we can rewrite the entire scenario to only use debug ids for accessing widgets :

```
start

** starts the CsvSample EntryPoint
initApp

** pre-assertions
isNotVisible;gwt-debug-sampleView-label

assertText;*empty*;gwt-debug-sampleView-textBox
isNotEnabled;gwt-debug-sampleView-button

** actions
fillTextBox;test CSV;gwt-debug-sampleView-textBox
click;gwt-debug-sampleView-button

** assertions
isVisible;gwt-debug-sampleView-label
assertText;Hello test CSV;gwt-debug-sampleView-label
```

## Scenario with server calls

Now that you know how to do it with the CSV grammar and understand its basics, let's write a more complex scenario where server calls are done.

First of all, add the `RpcSampleView` from the [Mocking RPC services sample](Mocking-RPC-services) to the RootPanel when starting the app :

```java
public class CsvSample implements EntryPoint {

  private SampleView sampleView;
  
  public void onModuleLoad() {
    sampleView = new SampleView();
    RootPanel.get().add(sampleView);
    
    RootPanel.get().add(new RpcSampleView());
  }
}
```

Than, declare the `GreetingService` servlet implementation the `web.xml` :

```xml
<servlet>
  <servlet-name>greetServlet</servlet-name>
  <servlet-class>com.googlecode.gwt.test.sample.server.GreetingServiceImpl</servlet-class>
</servlet>

<servlet-mapping>
  <servlet-name>greetServlet</servlet-name>
  <url-pattern>/CsvSample/greet</url-pattern>
</servlet-mapping>
```

Like we did earlier for `SampleView`, add relevant debug ids to `RpcSampleView` widgets :

```java
public class RpcSampleView extends Composite {

  ...
  
  public RpcSampleView() {
    initWidget(uiBinder.createAndBindUi(this));
    label.setVisible(false);
    button.setEnabled(false);
      
    ensureDebugId("rpcSampleView");
  }
  
  @Override
  protected void onEnsureDebugId(String baseID) {
    button.ensureDebugId(baseID + "-button");
    label.ensureDebugId(baseID + "-label");
    textBox.ensureDebugId(baseID + "-textBox");
  }
  
  ... 
}
```

TODO

## Using macros

TODO