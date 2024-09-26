## I wait {int} seconds
The purpose of this step is typically to delay execution, allowing you to observe the test's behavior or wait for certain conditions on the page (though using explicit waits like this is generally discouraged in favor of more efficient wait methods such as WebDriver's waits).
```gherkin
And I wait 5 seconds
```

## I take a screenshot