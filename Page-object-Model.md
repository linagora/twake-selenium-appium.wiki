In Selenium Java with Cucumber, the Page Object Model (POM) design pattern separates the test logic from the page structure by creating classes that represent web pages. This makes your tests easier to maintain, improves code readability, and promotes reusability.

## Purpose of POM :
* Separation of concerns: Keeps page element locators and actions separate from the test logic.
* Reusability: Pages and their methods can be reused across different test cases.
* Maintainability: If locators change, you only need to update them in one place (the page class), rather than in multiple tests.
* Simplified test code: Test code becomes more readable and maintainable, focusing only on actions, not on how those actions are performed.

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