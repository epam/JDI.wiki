**Label** – the textual or symbolic element, which enables easy interactions with small elements, that are hard to click, such as checkboxes and radio-buttons. The state of element, to which label is bounded, changes after label receives a click.

![Label](https://epam-my.sharepoint.com/personal/taisiia_kozlova_epam_com/_layouts/15/guestaccess.aspx?docid=0f7f274cd53044aa8b114a3de2865d811&authkey=AZ0OB10WFeoqEnMG2LC9nZ4&expiration=2017-11-14T13%3A46%3A03.000Z&e=e7ce4b93ba72412ba2d20267c7f493ea)

Labels and buttons are similar in scope of interactions with them, and thus labels and buttons have common set of methods. 

Here is the list of available methods.

|Method | Description | Return Type
--- | --- | ---
**click()**|Click on label |void
**getText()**| Retrieve label text|String

Initialization:

```java
@FindBy(xpath = "//label xpath")
public Label label;
```

Action > Examples:

```java
@Test
public void clickLabelExample() {
    label.click();
}


@Test
public void getLabelTextExample() {
    String expected = "label text";
    String actual = label.getText();
    Assert.assertEquals(actual, expected);
}
```

[See more examples on GitHub](https://github.com/epam/JDI/blob/master/Java/Tests/jdi-uitest-webtests/src/test/java/com/epam/jdi/uitests/testing/unittests/tests/common/LabelTests.java)