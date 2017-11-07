**Image** – simply a graphical element, residing on a web page. Various pictures, logos or photos may be categorized as images. Images, being rather substantive elements, may be subjects of limited number of actions. Usually, you would only wish to click on them, or get their source, or perhaps view the tip, if any is available.

Example:


![Image](https://github.com/epam/JDI/blob/master/TestApplications/Docs%20Images/image.png)

Here is the list of available methods.


|Method | Description | Return Type
--- | --- | ---
**click()**|Click on image |void
**getSource()**| Get image source|String
**getTip()**|Get image tip/alt/hint text |String

Initialization:

```java
@FindBy(xpath = "//image xpath")
public Image image;
```

Action > Examples:

```java
@Test
public void getImageSourceExample() {
    String expected = "image source";
    String actual = image.getSource();
    Assert.assertEquals(actual, expected);
}

@Test
public void getImageTipExample() {
    String expected = "image tip";
    String actual = image.getTip();
    Assert.assertEquals(actual, expected);
}
```

[See more examples on GitHub](https://github.com/epam/JDI/blob/master/Java/Tests/jdi-uitest-webtests/src/test/java/com/epam/jdi/uitests/testing/unittests/tests/common/ImageTests.java)
