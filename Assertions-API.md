We believe that the most valuable part of a test are its assertions. Clear and concise assertions makes your tests better and help to understand what is broken when, after some refactoring, a test written months ago turns red.

That's why **gwt-test-utils** has to provide an API to write understandable assertions on GWT component as easily as possible.

## A fest-assert extension for Widgets

[fest-assert](https://github.com/alexruiz/fest-assert-2.x) is an amazing library to substitute JUnit or TestNG assertions. Once you start using it, you can't go back. <br/>
That's why we decided implement a `GwtAssertions` utilities class based on `Assertions` to provide the same comfort for writing and the same level of feedback whenever an assertion fails. See by yourself :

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

Quite a time saver, isn't it ? Moreover, the code completion offered by any Java IDE will remember you all the assertions available for the widget to verify so you could easily chain those which make sense for your test.

The default feedback is also improved. For example, if it turns out the button is actually **not** attached, let's see what you'd get :

#### with JUnit assertions :

```
java.lang.AssertionError:
```

#### with gwt-test-utils assertions :

```
java.lang.AssertionError: [Button] should be attached
```

<br/>
_**Note:** We strongly recommend importing the `com.googlecode.gwt.test.assertions.GwtAssertions.assertThat()` method statically (see [How to do this easily in Eclipse](http://piotrjagielski.com/blog/working-with-static-imports-in-eclipse/))._


## Extending the Assertions API