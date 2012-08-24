To be able to run client code in a JVM without any servlet container or browser plugin, **gwt-test-utils** requiers a `META-INF/gwt-test-utils.properties` configuration file at the root of your project test classpath.

Assuming your application consists of two GWT modules and you want to test both, you'll have to declare them in this `gwt-test-utils.properties`: 

```
com.example.mywebapp.YourModule1 = gwt-module
com.example.mywebapp.YourModule2 = gwt-module
```

Each declared module will be parsed by **gwt-test-utils** to build the set of classes which will be compiled in JavaScript and operated some magic modifications on them.

Note that you won't have to declare modules which are inherited by the module you've declared in _gwt-test-utils.properties_ file. 
So, if `YourModule2` was inheriting `YourModule1`, it would be useless to declare `YourModule1` in your configuration file.

## First view unit test

In this example, we have a GWT module named `com.googlecode.gwt.test.sample.Sample` with a very simple `SampleView` written with UiBinder.

#### UiBinder file:

```xml
<ui:UiBinder xmlns:ui="urn:ui:com.google.gwt.uibinder" xmlns:g="urn:import:com.google.gwt.user.client.ui">
  <g:HTMLPanel>
    <g:Button ui:field="button">Display something</g:Button>
    <g:Label ui:field="label" />
  </g:HTMLPanel>
</ui:UiBinder> 
```
#### Java file:

```java
public class SampleView extends Composite {

  interface SampleViewUiBinder extends UiBinder<Widget, SampleView> { }
  
  private static SampleViewUiBinder uiBinder = GWT.create(SampleViewUiBinder.class);
  
  @UiField
  Button button;
  
  @UiField
  Label label;
  
  public SampleView() {
    initWidget(uiBinder.createAndBindUi(this));
  }
  
  @UiHandler("button")
  void onClick(ClickEvent e) {
    label.setText("The button was clicked !");
  }
  
}
```

When the button is clicked, the label displays "_The button was clicked !_". Couldn't be simpler !

What we want is a unit test which asserts that clicking the button will always display "_The button was clicked !_" in the label.

#### gwt-test-utils configuration:

Create the `META-INF/gwt-test-utils.properties` at the root of your test classpath:

```
com.googlecode.gwt.test.sample.Sample = gwt-module
```

#### Unit test:

```java
@GwtModule("com.googlecode.gwt.test.sample.Sample")
public class SampleViewTest extends GwtTest {
  
  @Test
  public void clickOnButtonShouldDisplayMessageInLabel() {
    // Arrange
    SampleView view = new SampleView();
    // ensure the label is visible and empty at init
    GwtAssertions.assertThat(view.label).isVisible().textEquals("");
    
    // Act : simulate the click event
    Browser.click(view.button);
    
    // Assert: label should be visible and filled
    GwtAssertions.assertThat(view.label).isVisible().textEquals("The button was clicked !");
  }
}
```

* The test class *must* extends `GwtTest` or one of its subclasses instead of the standard `GWTTestCase`. It provides the mechanism to allow the instanciation of GWT components without any web server.

* The test class **must** be annoted with `GwtModule`to tell _gwt-test-utils_ which module is under test in the current test class. **Be carefull to use a module you've declared in your META-INF/gwt-test-utils.properties** with the `gwt-module` key/value pair. Otherwise, an exception would be thrown.

* The `Browser` class provides some helpful methods to simulate user events, such as click, double-click, blur, etc. More details [here](Using-events).

* The`GwtAssertions` is an extension of [fest-assert](https://github.com/alexruiz/fest-assert-2.x) which provides fluent assertions for GWT widgets. More details [here](Assertions-API).