In the [previous example](Mocking-RPC-services), we wanted to unit test a GWT view which interacts with the server through a `RemoteService`. It made sense to mock this service in unit tests, where we wanted to test the view behavior only and explicit its interaction with other objects as much as possible.

But you also may want to test a more complex system, where a lot of class are involved. In such cases, we'll speak about writing _integration tests_. <br/>
**gwt-test-utils** is perfectly suited for integration testing, where its speed compared to a full-stack system (browser + Servlet container) is **amazing**.

The only downside of using **gwt-test-utils** for integration tests is you'll have to mock the entire Servlet API. Don't worry, it's quite a simple thing to do ;-)

## Our application code

To illustrate how to mock the Servlet API, we'll use exactly the same [sample application](Mocking-RPC-services#Our-application-code) we wrote the illustrate _how to mock RPC services_.

The only difference will be the test class, which will extends the simple `GwtTest` instead of one of its "Mock" subtype :

```java
@GwtModule("com.googlecode.gwt.test.sample.MockSample")
public class RpcSampleViewMockingServletTest extends GwtTest {

  @Test
  public void clickOnButtonShouldDisplayMessageInLabel() {
    // Arrange
    RpcSampleView view = new RpcSampleView();
    view.textBox.setText("Ben Linus");
    view.button.setEnabled(true);
    assertThat(view.label).isNotVisible();
    
    // Act
    Browser.click(view.button);
    
    // Assert
    assertThat(view.label).isVisible().textContains("Hello, Ben Linus!");
  }
  
}
```

Running this test throws a `com.googlecode.gwt.test.exceptions.GwtTestRpcException` with message : <br/>
_"Illegal call to com.googlecode.gwt.test.sample.server.GreetingServiceImpl.getServletConfig() : You have to set a valid ServletMockProvider instance through RpcSampleViewMockingServletTest.setServletMockProvider(..) method"_

In `GreetingServiceImpl.greetServer(...)` implementation, we have those two lines : 

```java
String serverInfo = getServletContext().getServerInfo();
String userAgent = getThreadLocalRequest().getHeader("User-Agent");
```

In case where a `RemoteService` implementation needs an access to the current `ServletConfig`, `HttpServletRequest` or `HttpServletResponse`, you'll need return a mock.

**gwt-test-utils** provides a [ServletMockProvider](https://github.com/gwt-test-utils/gwt-test-utils/blob/master/gwt-test-utils/src/main/java/com/googlecode/gwt/test/rpc/ServletMockProvider.java) interface which will be used every time a `RemoteServiceServlet` implementation calls 
<a href="http://google-web-toolkit.googlecode.com/svn/javadoc/latest/com/google/gwt/user/server/rpc/AbstractRemoteServiceServlet.html#getThreadLocalRequest()">getThreadLocalRequest()</a>, <a href="http://google-web-toolkit.googlecode.com/svn/javadoc/latest/com/google/gwt/user/server/rpc/AbstractRemoteServiceServlet.html#getThreadLocalResponse()">getThreadLocalResponse()</a> or <a href="http://docs.oracle.com/cd/E17802_01/products/products/servlet/2.3/javadoc/javax/servlet/GenericServlet.html#getServletConfig()">getServletConfig()</a>. Custom implementations of this interface are setted using the protected `setServletMockProvider`method available in your `GwtTest` subclasses.

Here is you to setup a simple ServletMockProvider in the `RpcSampleViewMockingServletTest` class :

```java
@Before
public void before() {
  // use the provided adapter to implement only the methods you need for your test
  setServletMockProvider(new ServletMockProviderAdapter() {
  
    @Override
    public ServletConfig getMockedConfig(AbstractRemoteServiceServlet remoteService) {
      // mock the serverInfo in ServerConfig
      MockServletContext context = new MockServletContext();
      context.setServerInfo("mocked-server-info");
      
      return new MockServletConfig(context);
    }
    
    @Override
    public HttpServletRequest getMockedRequest(AbstractRemoteServiceServlet rpcService, Method rpcMethod) {
      // mock the user-agent header in HttpServletRequest
      MockHttpServletRequest mock = new MockHttpServletRequest();
      mock.addHeader("User-Agent", "mocked-user-agent");
      
      return mock;
    }
  });
  
}
```

With this configuration, you can safely expect that:

```java
getServletContext().getServerInfo(); // always returns "mocked-server-info"
getThreadLocalRequest().getHeader("User-Agent"); // always returns "mocked-user-agent"
```

_**Note: gwt-test-utils** comes with a set of mock implementations for most servlet API objects you may want to use to build your mocks: [MockHttpServletRequest](https://github.com/gwt-test-utils/gwt-test-utils/blob/master/gwt-test-utils/src/main/java/com/googlecode/gwt/test/web/MockHttpServletRequest.java), [MockHttpServletResponse](https://github.com/gwt-test-utils/gwt-test-utils/blob/master/gwt-test-utils/src/main/java/com/googlecode/gwt/test/web/MockHttpServletResponse.java), [MockHttpSession](https://github.com/gwt-test-utils/gwt-test-utils/blob/master/gwt-test-utils/src/main/java/com/googlecode/gwt/test/web/MockHttpSession.java), [MockServletConfig](https://github.com/gwt-test-utils/gwt-test-utils/blob/master/gwt-test-utils/src/main/java/com/googlecode/gwt/test/web/MockServletConfig.java), [MockServletContext](https://github.com/gwt-test-utils/gwt-test-utils/blob/master/gwt-test-utils/src/main/java/com/googlecode/gwt/test/web/MockServletContext.java), [MockRequestDispatcher](https://github.com/gwt-test-utils/gwt-test-utils/blob/master/gwt-test-utils/src/main/java/com/googlecode/gwt/test/web/MockRequestDispatcher.java)._

Now that you have mocked _serverInfo_ and _userAgent_ data, you know exactly what should be displayed in the displayed popup. Change the assertions part of your unit test like this : 

```java
// Assert : Check the dialogbox is shown and its html is like expected
assertThat(dialogBox()).isShowing().textEquals("Remote Procedure Call");
assertThat(serverResponseLabel()).htmlEquals("Hello, World!<br><br>I am running mocked-server-info.<br><br>It looks like you are using:<br>mocked-user-agent");
assertThat(errorLabel()).isVisible().textEquals("");
```````


**_Sources of this sample are available [here](https://github.com/gwt-test-utils/gwt-test-utils-samples/tree/master/sample-mock)._**