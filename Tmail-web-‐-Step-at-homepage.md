## I am on Twake Mail home page
```gherkin
When I am on Twake Mail home page
```
The purpose of this step is to:
- Log the action: Track that the test is navigating to the Twake Mail home page and logging that action.
- Navigate to the home page: Ensure the test navigates to the correct starting point (the Twake Mail home page).
- Verify page load: Check that a critical element (the search input field) is visible, confirming the page has loaded properly.

This step is particularly useful for scenarios where tests need to verify the correct loading and functionality of a web page before further interactions. It ensures the user is on the right page and can proceed with other actions in the test.

## I see Search Input
(TBD)

## I see Compose Button of Tmail Dashboard
```gherkin
Then I see Compose Button of Tmail Dashboard
```
The purpose of this step is to:
- Log the action: Track that the test is checking for the "Compose" button on the Tmail Dashboard.
- Locate the Compose button: Find the "Compose" button element on the page to ensure it exists.
- Verify the button is visible: Confirm that the "Compose" button is visible and interactable, ensuring the page is fully loaded.

This step is useful for validating that the essential elements of the Tmail Dashboard are present and visible before the user can interact with them. It's particularly important for scenarios where the "Compose" button must be clicked or interacted with in subsequent steps.

## I see dialog {string} with content is {string}
```gherkin
Then I see dialog "Warning" with content is "Are you sure you want to delete this?"
```
The purpose of this step is to:
- Log the action: Track the verification of the dialog's title and content in the test report.
- Verify the dialog title: Ensure that the dialog title matches the expected value provided in the feature file.
- Verify the dialog content: Ensure that the dialog content/message matches the expected value provided in the feature file.

This step is particularly useful for validating dialogs or pop-ups in a web application to ensure they appear with the correct text before proceeding with further actions in the test.

## ??