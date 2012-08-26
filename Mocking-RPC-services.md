Frequently, your presentation layer will call remote services using _GWT-RPC_.<br/>
In unit tests, you will need to mock the server calls. **gwt-test-utils** provides an elegant way to do it, using either the [EasyMock](http://easymock.org/) or the [Mockito](http://mockito.org/) mocking framework.

Mocking RPC services is much like [mocking any other classes](Mocking), with a few specificities, like asynchronous callback handling. 

## Our application code

We will modify the [previous sample]((Mocking) to use `GreetingService`, the sample RemoteService class auto-generated when you create a new Web Application Project.

#### RpcSampleView.ui.xml :

```xml
<ui:UiBinder xmlns:ui="urn:ui:com.google.gwt.uibinder" xmlns:g="urn:import:com.google.gwt.user.client.ui">
  <g:HTMLPanel>
    <g:TextBox ui:field="textBox"></g:TextBox>
    <g:Button ui:field="button">Say Hello</g:Button>
    <g:Label ui:field="label" />
  </g:HTMLPanel>
</ui:UiBinder> 
```
#### RpcSampleView.java:

```java
public class RpcSampleView extends Composite {

  interface RpcSampleViewUiBinder extends UiBinder<Widget, RpcSampleView> { }
  
  private static RpcSampleViewUiBinder uiBinder = GWT.create(RpcSampleViewUiBinder.class);
  
  @UiField
  Button button;
  
  @UiField
  Label label;
  
  @UiField
  TextBox textBox;
  
  GreetingServiceAsync greetingService = GWT.create(GreetingService.class);
  
  public RpcSampleView() {
    initWidget(uiBinder.createAndBindUi(this));
    label.setVisible(false);
    button.setEnabled(false);
  }
  
  @UiHandler("button")
  void onClick(ClickEvent e) {
    greetingService.greetServer(textBox.getText(), new AsyncCallback<String>() {
      public void onFailure(Throwable caught) {
        label.setText("Server error: " + caught.getMessage());
        label.setVisible(true);
      }
      
      public void onSuccess(String result) {
        label.setText(result);
        label.setVisible(true);
      }
    });
  }
  
  @UiHandler("textBox")
  void onKeyPress(KeyUpEvent e) {
    button.setEnabled(textBox.getText().trim().length() > 0);
    label.setVisible(false);
  }

}
```

Clicking the button will make a server call through `greetingService.greetServer(...)`. If it goes well, the label would greet him with the text computed server side. Otherwise, the same label would display the thrown error's message.<br/>
What we want is testing both cases by mocking the RemoteService call.

## Using EasyMock

1. Add the _EasyMock_ maven dependency :
```xml
<dependency>
  <groupId>org.easymock</groupId>
  <artifactId>easymock</artifactId>
  <version>3.0</version>
  <scope>test</scope>
</dependency>
```

2. In order to use the _EasyMock_ mocking framework, your tests need to extend  `GwtTestWithEasyMock`.

3. Declare your mock RemoteService Async interface using **gwt-test-utils**'s own `@Mock` annotation.

```java
@GwtModule("com.googlecode.gwt.test.sample.MockSample")
public class RpcEasyMockSample extends GwtTestWithEasyMock {

  @Mock
  private GreetingServiceAsync greetingServiceAsync;
  
  @Test
  public void clickOnButtonShouldDisplayMessageInLabelWhenRpcSuccess() {
    // Arrange
    RpcSampleView view = new RpcSampleView();
    view.textBox.setText("Ben Linus");
    view.button.setEnabled(true);
    assertThat(view.label).isNotVisible();
    
    // expect service invocation
    greetingServiceAsync.greetServer(EasyMock.eq("Ben Linus"), EasyMock.isA(AsyncCallback.class));
    expectServiceAndCallbackOnSuccess("Mocked hello message");
    
    // EasyMock.replay(..) for every @Mock objects
    replay();
    
    // Act
    Browser.click(view.button);
    
    // Assert
    // EasyMock.verify(..) for every @Mock objects
    verify();
    assertThat(view.label).isVisible().textEquals("Mocked hello message");
  }
  
  @Test
  public void clickOnButtonShouldDisplayErrorInLabelWhenRpcFailure() {
    // Arrange
    RpcSampleView view = new RpcSampleView();
    view.textBox.setText("Ben Linus");
    view.button.setEnabled(true);
    assertThat(view.label).isNotVisible();
    
    // expect service invocation
    greetingServiceAsync.greetServer(EasyMock.eq("Ben Linus"), EasyMock.isA(AsyncCallback.class));
    expectServiceAndCallbackOnFailure(new RuntimeException("expected mocked runtime exception"));
    
    // EasyMock.replay(..) for every @Mock objects
    replay();
    
    // Act
    Browser.click(view.button);
    
    // Assert
    // EasyMock.verify(..) for every @Mock objects
    verify();
    assertThat(view.label).isVisible().textEquals("Server error: expected mocked runtime exception");
  }
  
}
```

*{{{@Mock}}}* tells *gwt-test-utils* to create a mock object using EasyMock.

*{{{expectServiceAndCallbackOnSuccess(Object result)}}}* tells to make the mocked object return the "result" object as a success response to the last call.

*{{{expectServiceAndCallbackOnFailure(Throwable t)}}}* tells to make the mocked object return the "t" exception as a failure response to the last call.

*{{{replay()}}}* will call {{{EasyMock.replay(..)}}} on each declared {{{@Mock}}} in the test class.

*{{{verify()}}}* will call {{{EasyMock.verify(..)}}} on each declared {{{@Mock}}} in the test class.

= Unit tests using Mockito =

Now, let's see how we can achieve the same thing using Mockito.

First, you have to add the mockito maven dependency :

{{{
<dependency>
   <groupId>org.mockito</groupId>
   <artifactId>mockito-core</artifactId>
   <version>1.8.5</version>
   <scope>test</scope>
</dependency>
}}}

Things are quite similar, but this time, of course, with a Mockito-like syntax :

{{{
public class RPCCompositeTest extends GwtTestWithMockito {

   @Mock
   private RCPServiceAsync service;

   private RPCComposite composite;

   @Override
   public String getModuleName() {
      // return the full qualifed name of your GWT module
      return "com.example.mywebapp.GwtTestSample";
   }

   @Before
   public void init() throws Exception {
      composite = new RPCComposite();
   }

   @Test
   public void checkRPCCallSuccess() {
      //Setup
      Button button = GwtReflectionUtils.getPrivateFieldValue(composite, "button");
      Label label = GwtReflectionUtils.getPrivateFieldValue(composite, "label");

      doSuccessCallback("mocked call").when(service).sayHello(eq("OCTO"), any(AsyncCallback.class));

      // Test
      Assert.assertEquals(null, label.getText());

      // click to call server back
      Browser.click(button);

      // Assert
      verify(service).sayHello(eq("OCTO"), any(AsyncCallback.class));
      Assert.assertEquals("mocked call", label.getText());
   }

   @Test
   public void checkRPCCallFailure() {
      //Setup
      Button button = GwtReflectionUtils.getPrivateFieldValue(composite, "button");
      Label label = GwtReflectionUtils.getPrivateFieldValue(composite, "label");

      service.sayHello(EasyMock.eq("OCTO"), EasyMock.isA(AsyncCallback.class));

      doFailureCallback(new Exception("Mocked exception")).when(service).sayHello(eq("OCTO"), any(AsyncCallback.class));

      Assert.assertEquals(null, label.getText());

      // Test
      // click to call server back
      Browser.click(button);

      // Assert
      verify(service).sayHello(eq("OCTO"), any(AsyncCallback.class));
      Assert.assertEquals("Failure : Mocked exception", label.getText());
   }
}
}}}

*{{{@Mock}}}* tells *gwt-test-utils* to create a mock object using Mockito. Both gwt-test-utils or Mockito annotation can be used.

*{{{doSuccessCallback(Object result)}}}* tells to make the mocked object return the "result" object as a success response.

*{{{doFailureCallback(Throwable t)}}}* tells to make the mocked object return the "t" exception as a failure response.

*{{{verify(Object mock)}}}* is a Mockito static method to check a method was actually call with expected parameters.