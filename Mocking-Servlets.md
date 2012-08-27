In the [previous example](Mocking-RPC-services), we wanted to unit test a GWT view which interacts with the server through a `RemoteService`. It made sense to mock this service in unit tests, where we wanted to test the view behavior only and explicit its interaction with other objects as much as possible.

But you also may want to test a more complex system, where a lot of class are involved. In such cases, we'll speak about writing _integration tests_. <br/>
**gwt-test-utils** is perfectly suited for integration testing, where its speed compared to a full-stack system (browser + Servlet container) is **amazing**.

The only downside of using **gwt-test-utils** for integration tests is you'll have to mock the entire Servlet API. Don't worry, it's quite a simple thing to do ;-)

## Our application code

To illustrate how to mock the Servlet API, we'll use exactly the same [sample application](Mocking-RPC-services#Our-application-code) we wrote the illustrate _how to mock RPC services_.

The only difference will be the test class, which will extends the simple `GwtTest` instead of one of its "Mock" subtype :

```java

```

**_Sources of this sample are available [here](https://github.com/gwt-test-utils/gwt-test-utils-samples/tree/master/sample-mock)._**