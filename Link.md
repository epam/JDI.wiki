**Link** – the element that specifies relationship between the current document and some external resource. Click on a link may lead to various events including download of a file and opening a new web-page in the same or new browser-tab.

![Link](https://epam-my.sharepoint.com/personal/taisiia_kozlova_epam_com/_layouts/15/guestaccess.aspx?docid=0da04980563cf4823942343fc98d3b5b1&authkey=ASPbWN-0xbi-_dUsBiP2-i4&expiration=2017-11-14T13%3A53%3A30.000Z&e=e3f4541e2e97459c816165b70b980b16)

|Method | Description | Return Type
--- | --- | ---
**click()**|Click on link |void
**getURL()**|Get link destination |URL
**getReference()**| Get link destination|String
**waitReference(String)**| Wait while link destination contains expected text. Returns link destination|String
**waitMatchReference(String)**|Wait while link destination contains expected text. Returns link destination |String
**getTooltip()**| Get links tooltip|String

Initialization:

```java
@FindBy(xpath = "//link xpath")
public Link link;
```

Action > Examples:

```java
@Test
public void clickLinkExample() {
    link.click();
}


@Test
public void getLinkReferenceExample() {
    String expected = "link URL";
    String actual = link.getReference();
    Assert.assertEquals(actual, expected);
}

@Test
public void getLinkTooltipExample() {
    String expected = "link tooltip";
    String actual = link.getTooltip();
    Assert.assertEquals(actual, expected);
}
```

[See more examples on GitHub](https://github.com/epam/JDI/blob/master/Java/Tests/jdi-uitest-webtests/src/test/java/com/epam/jdi/uitests/testing/unittests/tests/common/LinkTests.java)
