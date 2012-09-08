When testing things, you often have to access objects you don't have access to, because they are hidden implementation details, like private fields, DOM attached widgets, etc.

There are many way to access those kind of objects  with **gwt-test-utils**. This page sums up every techniques you could use and when to use a specific one.

## Package protected fields

The most easy way to access a private field in a test is to make this field package protected and write the unit test in the same package as the declaring class. This is a standard Java technique ;-)

### How it works

Assuming you have some view with a private button field, just remove the `private` modifier on this field. 

```java
package com.googlecode.gwt.test.sample.client;

public class SampleView extends Composite {

  Button button;
   
   ...
}
```

Write your unit test in the same package as the `SampleView`class and you will able to access like it's public :

### When to use it

As often as possible !

## HTML IDs

### How it works

### When to use it

## Reflection

### How it works

### When to use it

## Introspection paths

### How it works

### When to use it