**Text** is a combination of letters and textual symbols. When performing testing, text is used in most operations: when typing text into login-field, finding a button with some certain text in it, or checking if actual text matches expected one. 

![Text](https://epam-my.sharepoint.com/personal/taisiia_kozlova_epam_com/_layouts/15/guestaccess.aspx?docid=0ec76ad38e51d41539abe875b3fc218bc&authkey=AZucKhJ1Y35rXfA2wtXytn0&expiration=2017-11-14T14%3A04%3A15.000Z&e=99a1019875d9420a84fe14b089d0d35a)

|Method | Description | Return Type
--- | --- | ---
**getText()**| Get element’s text|String
**waitText(String)**| Wait while element’s text contains expected text. Returns element’s text|String
**waitMatchText(String)**| Wait while element’s text matches regEx. Returns element’s text|String

Initialization:

```java
@FindBy(xpath = "//text xpath")
public Text text;
```

Action > Examples:

```java
@Test
public void getTextExample() {
    String expected = "this is the text we expect to see";
    String actual = text.getText();
    Assert.assertEquals(actual, expected);
}
```

[See more examples on GitHub](https://github.com/epam/JDI/blob/master/Java/Tests/jdi-uitest-webtests/src/test/java/com/epam/jdi/uitests/testing/unittests/tests/common/TextTests.java)