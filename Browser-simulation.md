In UI tests, you'll probably want to check that expected behaviors do occur when the user interacts with the UI components, like clicking on a button or filling a text box.

**gwt-test-utils** provides ways to simulate this user interaction and the corresponding DOM events. So let's talk about how a web browser is simulated !

## Using predefined events

In the [previous sample](Unit-testing-basics), we wanted to test that a message is displayed when the user fills the textbox and then clicks on the button. We can achieve this by simulating the 'fill text' action and a DOM 'click' event using the static methods `Browser.fillText()` and `Browser.click()`:

```java
@Test
public void clickOnButtonShouldDisplayMessageInLabel() {
  // Arrange
  SampleView view = new SampleView();
  // ensure the widgets state at init
  assertThat(view.label).isNotVisible();
  assertThat(view.button).isVisible().isNotEnabled();
  
  // Act  
  Browser.fillText(view.textBox, "Jack Shephard");
  // the button should be enabled now
  Browser.click(view.button);
  
  // Assert: label should be visible and filled
  assertThat(view.label).isVisible().textEquals("Hello Jack Shephard");
}
```

`Browser` provides many predefined methods to simulate various events, like `blur()`, `change()`, etc.

## Using custom events

Your application might also react to some slightly more complex events, like pressing a combination of keys.<br/>
For such a case, you can simulate this kind of event by using an `EventBuilder` to build it, and then firing it with the `dispatchEvent()` method of `Browser`  :

```java
@Test
public void complexClickOnButtonShouldDisplayMessageInLabel() {
  // Arrange
  SampleView view = new SampleView();
  view.textBox.setText("Ben Linus");
  view.button.setEnabled(true);
  assertThat(view.label).isNotVisible();
  
  // Act : simulate a complex event (ctrl + shift + click)
  Event clickEvent = EventBuilder.create(Event.ONCLICK)
    .setCtrlKey(true)
    .setShiftKey(true)
    .build();
  Browser.dispatchEvent(button, clickEvent);
  
  // Assert: label should be visible and filled
  assertThat(view.label).isVisible().textEquals("Hello Ben Linus");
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

## Browser's event loop simulation

TODO
