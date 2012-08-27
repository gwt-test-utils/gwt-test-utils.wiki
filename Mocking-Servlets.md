In the [previous example](Mocking-RPC-services), we wanted to unit test a GWT view which interacts with the server through a `RemoteService`. It made sense to mock this service in unit tests, where we wanted to test the view behavior only and explicit its interaction with other objects as much as possible.

But you also may want to test a more complex system, where a lot of class are involved. In such a case, we'll speak about writing _integration tests_. <br/>
**gwt-test-utils** is perfectly suited for integration testing, where its speed compared to a full-stack system (Browser + Plugin GWT + Servlet container) is **amazing**.

**_Sources of this sample are available [here](https://github.com/gwt-test-utils/gwt-test-utils-samples/tree/master/sample-mock)._**