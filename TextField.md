**TextField** – single-line field for various text input: ex. login, password, search criteria, etc.  

Example:


![TextField](https://github.com/epam/JDI/blob/master/TestApplications/Docs%20Images/Textfield.png)

Here is the list of available methods.


|Method | Description | Return Type
--- | --- | ---
**input(String)**|Input text in textfield|void
**newInput(String)**|Clear and input text in textfield|void
**clear()**|Clear textfield|void
**focus()**|Focus (click) on textfield|void

TextField Initialization:

```java
@FindBy(xpath = "//text-field xpath")
public TextField textField;
```

Action > Examples:

```java
@Test
public void textFieldInputExample() {
    String text = "some text";
    textField.input(text);
    Assert.assertEquals(textField.getText(), text);
}
```

[See more examples on GitHub](https://github.com/epam/JDI/blob/master/Java/Tests/jdi-uitest-webtests/src/test/java/com/epam/jdi/uitests/testing/unittests/tests/common/TextFieldTests.java)