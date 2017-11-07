**ComboBox** is a typical element of a user interface that enables users to choose one of several options. It may contain a combination of controls, such as sliders, text boxes, and drop-down lists. Its distinctive feature is presence of text-fields, usually above dropdowns, where users may manually input options kept in dropdowns.

![ComboBox](https://epam-my.sharepoint.com/personal/taisiia_kozlova_epam_com/_layouts/15/guestaccess.aspx?docid=0c1a7c07e97f9494b85ae259c76e05343&authkey=AaB5ikdGa4Du5vmDhN9HBo0&expiration=2017-11-14T14%3A40%3A38.000Z&e=73ccf8fcffbc477fae83768548e06adc)

Hence, the methods are the same as those for Dropdown, Tabs, Menu, etc. and TextField.

Initialization of ComboBox:

```java
public IComboBox <T> comboBox = new ComboBox<T>(//locators of textField and dropDownList);
	@Override
	protected String getTextAction () {
              return new Text(//locator of dropDownList).getText();
	}
};
```

Action > Examples:

```java
@Test
public void getAllOptionsNames() {
    String option = “String value“;
    comboBox.textField.sendKeys(option);
    Assert.assertTrue(comboBox.isSelected(option), true);
}
```

[See more examples on GitHub](https://github.com/epam/JDI/tree/master/Java/Tests/jdi-uitest-webtests/src/test/java/com/epam/jdi/uitests/testing/unittests/tests/complex)
