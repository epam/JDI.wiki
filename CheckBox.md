**CheckBox** – the element that allows user to make a binary choice, and thus, it may be put into one of the two states: checked or unchecked.

![CheckBox](https://epam-my.sharepoint.com/personal/taisiia_kozlova_epam_com/_layouts/15/guestaccess.aspx?docid=1b6ff38860912441392517ee2658a262f&authkey=ATItete5-0ylw2-NA7j3ibk&expiration=2017-11-14T12%3A15%3A24.000Z&e=30488798077443b398cdd09163421ebe)

JDI provides the following methods, which enable interactions with checkboxes:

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