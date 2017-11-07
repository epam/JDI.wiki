**DatePicker** – a type of text-field that only allows date-format input with separator-symbols, depending on the implementation, such as “.” and “/”, etc.

Example:

![DataPicker](https://github.com/epam/JDI/blob/master/TestApplications/Docs%20Images/Calendar.png)

JDI enables simple ways of interaction with text-fields, such as text input, text removal and cursor focus on chosen field.

Here is the list of available methods.


|Method | Description | Return Type
--- | --- | ---
**input(String)**|Input text in textfield|void
**newInput(String)**|Clear and input text in textfield|void
**clear()**|Clear textfield|void
**focus()**|Focus (click) on textfield|void

DatePicker Initialization:

```java
@FindBy(xpath = "//date-picker xpath")
public DatePicker datePicker;
```

Action > Examples:

```java
@Test
public void clearDatePickerExample() {
    Assert.assertTrue(!datePicker.getText().equals("")
    datePicker.clear();
}
```

[See more examples on GitHub](https://github.com/epam/JDI/blob/master/Java/Tests/jdi-uitest-webtests/src/test/java/com/epam/jdi/uitests/testing/unittests/tests/common/DatePickerTests.java)