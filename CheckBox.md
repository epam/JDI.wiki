**CheckBox** – the element that allows user to make a binary choice, and thus, it may be put into one of the two states: checked or unchecked.

Example:


![CheckBox](https://github.com/epam/JDI/blob/master/TestApplications/Docs%20Images/checkbox.png)

JDI provides the following methods, which enable interactions with checkboxes:

Here is the list of available methods.


|Method | Description | Return Type
--- | --- | ---
**check()**| Set checkbox checked|void
**uncheck()**|Set checkbox unchecked |void
**isChecked()**| Verify checkbox is checked|Boolean
**click()**|Change checkbox state |void

Initialization:
```java
@FindBy(xpath = "//checkbox xpath")
public CheckBox checkBox;
```
Action > Examples:

```java
@Test
public void checkBoxActionExamples() {
    checkBox.check();
    Assert.assertTrue(checkBox.isChecked()));

    checkBox.uncheck();
    Assert.assertFalse(checkBox.isChecked()));

    if (!checkBox.isChecked())

        checkBox.click();
}
```

[See more examples on GitHub](https://github.com/epam/JDI/blob/master/Java/Tests/jdi-uitest-webtests/src/test/java/com/epam/jdi/uitests/testing/unittests/tests/common/CheckboxTests.java)