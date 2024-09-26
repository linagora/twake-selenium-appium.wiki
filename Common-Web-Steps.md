## I open url {string}
```gherkin
When I open url "https://www.example.com"
```
The purpose of this step is to allow your test scenario to dynamically navigate to any URL provided in the feature file. It helps automate the process of opening a webpage during test execution and logs the action for tracking in reports.

## I send text {string} to the tag {string} has {string} is {string}
```gherkin
And I send text "Hello World" to the tag "input" has "type" is "text"
```
The purpose of this step is to:
- Log the action: Provide a clear report of the action being performed.
- Process the text: Handle any necessary transformations or configurations for the text.
- Dynamically locate the element: Find the correct web element using a combination of the tag, attribute, and attribute value.
- Send the text: Input the text into the located web element.
This method is flexible for dynamic interactions with web pages where elements can be located using different attributes. It ensures that the interaction is logged and performed correctly, enhancing both the maintainability and transparency of the test.


## I click on tag {string} has {string} is {string}
```gherkin
And I click on tag "button" has "class" is "submit-btn"
```
The purpose of this step is to:
- Log the action: Clearly report what element is being clicked in the test execution logs.
- Dynamically locate the element: Build a locator based on the tag, attribute, and attribute value to identify the exact element on the page.
- Perform the click: Use Selenium WebDriver (or another web automation tool) to interact with the web page and simulate a click on the identified element.
This method is useful for scenarios where the element to be clicked is identified by both its tag and a specific attribute, making it adaptable for different elements on a web page with varying attributes.


## I see tag {string} has text is {string}

## I press {string} on web

## I type {string} on web

## I type random content start with {string} on web