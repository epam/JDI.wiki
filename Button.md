  **Button** – simple graphic element that triggers some event when being clicked on. 

![Button](https://epam-my.sharepoint.com/personal/taisiia_kozlova_epam_com/_layouts/15/guestaccess.aspx?docid=11ac9407560ca4943b9106904f4092f62&authkey=AQYGgbEAji5DB5jnbKiO7iw&expiration=2017-11-14T11%3A51%3A18.000Z&e=a4b535b2f7854a9282d74e3bedde0429)

  The actions available are limited by nature of buttons. In most cases, you will just wish to click on them.

  Also, sometimes you might want to get the text from the button. 
In JDI this can be easily done with a simple method 
`getText()` that retrieves button text, no matter which tag of the element holds the text-value.  

|Method | Description | Return Type
--- | --- | ---
**click()** |Click on button  | void
**getText()** |Retrieve button text  | String

Initialization:

```java
@FindBy(xpath = "//button xpath")
public Button button;
```

Action > Examples:

```java
@Test
public void clickButtonExample() {
    button.click();
}


@Test
public void getButtonTextExample() {
    String expected = "button text";
    String actual = button.getText();
    Assert.assertEquals(actual, expected);
}

```

[See more examples on GitHub](https://github.com/epam/JDI/blob/master/Java/Tests/jdi-uitest-webtests/src/test/java/com/epam/jdi/uitests/testing/unittests/tests/common/ButtonTests.java)