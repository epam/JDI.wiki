**TextArea** is a form, which can hold an unlimited number of characters and lines, and the text renders in a fixed-width font.

![TextArea](https://epam-my.sharepoint.com/personal/taisiia_kozlova_epam_com/_layouts/15/guestaccess.aspx?docid=0e863903e35d045d19973e8f72459309f&authkey=Aek1AqSmfA9GYoCILUpD9qk&expiration=2017-11-14T14%3A07%3A58.000Z&e=8677817de10f47d18d90215bc1380e6b)


As TextArea can hold more than one line of text, JDI provides convenient ways of operating with them, such as adding new lines, or getting the whole text.

|Method | Description | Return Type
--- | --- | ---
**inputLines(String…)**|Clear textarea and Input several lines of text in textarea |void
**addNewLine(String)**| Add text in textarea from new line|void
**getLines()**|Get lines of text in textarea |String[]
**getLines().length**| Get count of lines in textarea|int

Initialization:

```java
@FindBy(xpath = "//text-area xpath")
public TextArea textArea;
```

Action > Examples:

```java
@Test
public void inputSeveralLinesExample() {
    String[] lines = {"line 1", "line2"};
    textArea.inputLines(lines);
    Assert.assertEquals(textArea.getLines(), lines);
}
```

[See more examples on GitHub](https://github.com/epam/JDI/blob/master/Java/Tests/jdi-uitest-webtests/src/test/java/com/epam/jdi/uitests/testing/unittests/tests/common/TextAreaTests.java)