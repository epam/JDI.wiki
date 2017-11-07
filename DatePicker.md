**DatePicker** – a type of text-field that only allows date-format input with separator-symbols, depending on the implementation, such as “.” and “/”, etc.

![DataPicker](https://epam-my.sharepoint.com/personal/taisiia_kozlova_epam_com/_layouts/15/guestaccess.aspx?docid=08ac1c399d0e04774b20f03e03317e73a&authkey=Ac5dZrzQW8NGqBX_sV5VLVo&expiration=2017-11-14T13%3A34%3A35.000Z&e=26a170bbacf84c6c905f8847f8e6c9a8)

JDI enables simple ways of interaction with text-fields, such as text input, text removal and cursor focus on chosen field.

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