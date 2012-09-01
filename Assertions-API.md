We believe that the most valuable part of a test are its assertions. Clear and concise assertions makes your tests better and help to understand what is broken when, after some refactoring, a test written months ago turns red.

That's why **gwt-test-utils** has to provide an API to write understandable assertions on GWT component as easily as possible.

## A fest-assert extension for Widgets

[fest-assert](https://github.com/alexruiz/fest-assert-2.x) is an amazing library to substitute JUnit or TestNG assertions. Once you start using it, you can't go back. <br/>
That's why we decided to extend it to provide both the same comfort for writing and the level of feedback whenever an assertion fails. See by yourself :

#### with JUnit assertions :

```java
Assert.assertTrue(view.button.isAttached());
Assert.assertTrue(view.button.isVisible());
Assert.assertTrue(view.button.isEnabled());
Assert.assertEquals("my button", view.button.getText());
```

#### with gwt-test-utils assertions :

```java
GwtAssertions.assertThat(view.button).isAttached().isVisible().isEnabled().textEquals("my button");
```

Quite a time saver, isn't it ? Moreover, the code completion offered i the assertions available for your widget type of the given object to verify

If it turns out the `Button` is actually **not** attached, you'll get a `java.lang.AssertionError` without any default message...

If it turns out the `Button` is actually **not** attached, you'll get a `java.lang.AssertionError` with the default message :

```
[Button] should be attached
```



We strongly recommend importing these statically ([How to do this easily in Eclipse](http://piotrjagielski.com/blog/working-with-static-imports-in-eclipse/)).


## Extending the Assertions API