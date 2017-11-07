**TextField** – single-line field for various text input: ex. login, password, search criteria, etc.  

![TextField](https://epam-my.sharepoint.com/personal/taisiia_kozlova_epam_com/_layouts/15/guestaccess.aspx?docid=004a749d26ea44984ba2f60afd8e5664c&authkey=AaBbPtCWnBCkRqXkibB-d3Y&expiration=2017-11-14T14%3A18%3A27.000Z&e=f659b718d59143618a54d9f143640067)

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