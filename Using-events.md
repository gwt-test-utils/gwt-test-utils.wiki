In UI tests, you'll probably want to check that expected behaviors do occur when the user interacts with the UI components, like clicking on a button or filling a text box.

**gwt-test-utils** provides ways to simulate this user interaction and the corresponding DOM events.

## Using predefined events

In this example, we want to test that something occurs when the user clicks on a button. We can achieve this by simulating the DOM 'click' event using the static method `Browser.click()`:

```java
@GwtModule("com.googlecode.gwt.test.sample.Sample")
public class SampleViewTest extends GwtTest {
  
  @Test
  public void clickOnButtonShouldDisplayMessageInLabel() {
    // Arrange
    SampleView view = new SampleView();
    // ensure the label is visible and empty at init
    GwtAssertions.assertThat(view.label).isVisible().textEquals("");
    
    // Act : simule the click event
    Browser.click(view.button);
    
    // Assert: label should be visible and filled
    GwtAssertions.assertThat(view.label).isVisible().textEquals("The button was clicked !");
  }
}
```

`Browser` provides many predefined methods to simulate various events, like `blur()`, `change()`, `dblclick()`, etc.

## Using custom events

Your application might also react to some slightly more complex events, like pressing a combination of keys.
For such a case, you can simulate this kind of event by using an `EventBuilder` to build it, and then firing it with the `dispatchEvent()` method of `Browser`  :

```java
   @Test
   public void checkClick() {
      // With this helper method, we can get private Widget in the composite
      Button button = GwtReflectionUtils.getPrivateFieldValue(composite, "button");
      Label label = GwtReflectionUtils.getPrivateFieldValue(composite, "label");
		
      // ensure label is empty
      Assert.assertEquals(null, label.getText());
		
      // simulates a complex event (click + ctrl + shift)
      Event clickEvent = EventBuilder.create(Event.ONCLICK).setCtrlKey(true).setShiftKey(true).setTarget(button.getElement()).build();
      Browser.dispatchEvent(button, clickEvent);
		
      // assert the label has been filled
      Assert.assertEquals("The button was clicked !", label.getText());
}
```

## Events validation

In real life, your favorite web browser won't allow you to trigger any event on a _disabled_ or _display:none_ UI components, such as text boxes, buttons, etc.<br/>
The `Browser` class does the same by checking the targeted widget state before dispatching any event on it.

There is a special case for _attached / detached_ widgets. Real browsers won't let you trigger events on detached widgets, since they aren't displayed on screen. But `Browser` class by default will be able to dispatch any event on a detached widget.<br/>
Actually, we decided that having to add a widget we want to unit test to the GWT `RootPanel` (or `RootLayoutPanel`) so it will be attached to the fake DOM was an unnecessary constraint.

This behavior can easily be overrided if you want `Browser` to check for a widget _attached / detached_ state before dispatching events on it. In your test class, just use the `GwtTest.setCanDispatchEventsOnDetachedWidgets(...)` protected method like that:

```java
@Before
public void setupBrowser() {
  setCanDispatchEventsOnDetachedWidgets(false);
}
```

Just keep in mind this feature is reseted to `true` between each tests.
