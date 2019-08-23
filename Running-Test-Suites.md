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
