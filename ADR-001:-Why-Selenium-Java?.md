ADR 001: Why Selenium Java?

Date: 2024-09-12

Status: Approved


## Context
- We need to build framework to test all Linagora products.

## Problem
- The team behind this framework is about 2 or 3 SDET.
- We don't know how complex the eco will become in feature.

## Options
### Playwright
1. Pros:
* Cross-browser support: Runs on Chrome, Firefox, and WebKit (Safari) with a single API.
* Multi-language support: Includes JavaScript, Python, C#, and Java.
* Auto-waiting mechanism: Reduces flaky tests by waiting for elements to be ready.
* Browser context isolation: Allows parallel test execution without interference.
* Headless and headful execution: Suitable for both speed and debugging.
* Network mocking and interception: Easy to simulate network conditions and application behavior.
* Device emulation: Supports mobile device emulation and responsive design testing.
* Detailed tracing and debugging: Provides video, screenshots, and trace files for troubleshooting.

2. Cons:
* Smaller community and ecosystem: Fewer tutorials and third-party tools compared to Selenium or Cypress.
* Resource-intensive: Running multiple browser contexts or tests can consume significant resources.
* Limited real-device support: Only emulates mobile devices, no support for actual devices.
* Challenging integration with Selenium Grid: Requires additional setup for distributed testing.
* Limited support for older browsers: Not ideal for testing on outdated browsers like Internet Explorer.


## Decision

We choose selenium because it is the most powerful tool. If we only have a small product, Selenium may be too powerful to use, but we are big.
1. **Broad browser support:** Selenium works with major browsers like Chrome, Firefox, Safari, and Edge, allowing cross-browser testing.
1. **Tool integration:** It integrates well with TestNG, JUnit, Cucumber, and Maven, creating a complete test framework.
1. **Large community:** Selenium has extensive documentation and a large support community.
1. **Rich libraries:** Offers robust libraries for interacting with web UI components.
1. **Scalability:** Easily extendable for complex testing like performance (JMeter), API (RestAssured), and mobile (Appium).
1. **Flexibility:** Supports various test levels (UI, integration, unit) and integrates smoothly with CI/CD pipelines.
1. **Remote control:** Selenium Grid allows remote browser control and parallel testing across environments.

We need it in Java because our developers feel comfortable with it. The dev team and QA team will work together on this framework.

## Consequences
- Positive: Faster learning curve for the team, easy integration with current stack.
- Negative: The core of this framework will be more complicated than a normal framework that has been built with Selenium.
