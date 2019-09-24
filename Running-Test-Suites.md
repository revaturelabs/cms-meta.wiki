#### Table of Contents
<!-- TOC depthFrom:2 -->
- [1. Get TestNG Link](#1-get-testng-link)
- [2. Install TestNG in Eclipse](#2-install-testng-in-eclipse)
- [3. Run Tests](#3-run-tests)


# 1. Get TestNG Link

Testing for this project is done in TestNG.

So, first, you need to grab the link from their site.

Navigate to testng.org, go to Eclipse, then Downloads

Copy the `beust.com/eclipse` link


# 2. Install TestNG in Eclipse

Go to Eclipse

Navigate to Help

Go to `Install New Software`

Go to `Add`

Paste the previous link

Click the checkbox

Click `Next`

Click `Accept`

Click Manage

Accept anyways

Restart Eclipse


# 3. Run Tests

Right click on `Content Service`

Click on `Run as...`

Click on `TestNG test`





===========================================

# Tests

The following includes documentation regarding running test suites and debugging within the front and back-end layers of CMS Force.

# Pages

* [Unit Tests](https://github.com/revaturelabs/cms-meta/wiki/Running-Test-Suites#unit-tests)
* [End-To-End Tests](https://github.com/revaturelabs/cms-meta/wiki/Running-Test-Suites#e2e)

## Unit tests

Unit tests validate the functionality of methods/functions without dependencies or manipulating data from the database. Additionally unit tests will verify the structure of web page elements.

### Front-End Layer

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

### Back-End Layer

Back-End tests utilize TestNg. For more information regarding TestNg see [the documentation.](https://testng.org/doc/).

## E2E

End-to-End testing checks for full systems integration and includes comprehensive tests to determine full functionality of CMS Force project.

To run E2E tests:
* Navigate to the front-end application layer within Angular.
* Run `npm run e2e` or `ng e2e --webdriver-update=false` to execute the end-to-end tests via [Protractor](http://www.protractortest.org/).
* If the webdriver version has a conflict with Chrome v74 then run the following commands:
  * `npx webdriver-manager clean`
  * `npx webdriver-manager update --versions.chrome=76.0.3809.100`
