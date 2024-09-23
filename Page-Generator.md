In Selenium Java with Cucumber, Page Generator is a design pattern that works in conjunction with the Page Object Model (POM). It is used to dynamically create and manage page objects at runtime, making the transition between different pages easier and cleaner.

## Purpose of Page Generator:
1. Efficient page transitions: Page Generator simplifies navigating from one page to another by instantiating page objects dynamically during the flow of the test.
1. Centralized object creation: It centralizes the creation of page objects, helping avoid repetitive code. You don't need to create new instances of page objects manually in each test.
1. Better maintainability: If a constructor of a page class changes, you only need to update the Page Generator rather than multiple test classes.

## How it works:
The Page Generator will have a method to initialize and return an instance of a page class (like LoginPage, HomePage, etc.). It uses the WebDriver instance to initialize the page and return it.

## Code Example:
1. Page Object Class (LoginPage.java)
```java
package pages;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;

public class LoginPage {

    WebDriver driver;

    // Constructor
    public LoginPage(WebDriver driver) {
        this.driver = driver;
    }

    // Page elements (locators)
    By usernameField = By.id("username");
    By passwordField = By.id("password");
    By loginButton = By.id("loginButton");

    // Actions
    public void enterUsername(String username) {
        WebElement usernameElement = driver.findElement(usernameField);
        usernameElement.sendKeys(username);
    }

    public void enterPassword(String password) {
        WebElement passwordElement = driver.findElement(passwordField);
        passwordElement.sendKeys(password);
    }

    public void clickLoginButton() {
        WebElement loginBtn = driver.findElement(loginButton);
        loginBtn.click();
    }
}
```