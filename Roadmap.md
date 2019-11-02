## 2.4

* Introduce `@codecept-js/configure` by default, to easily toggle headless mode
* Enable `retryFailedStep` plugin for new setups.

## 3.0

* Prepare meta-package or installer to install codeceptjs+codecept-ui
* Use `[` char to detect CSS locator. Current chars for CSS locators: `.` and `#`
* Drop support for NodeJS < 11.7 (so we could use workers)

## Backlog

* Shadow-DOM locator integration with webdriverio 5.x
* Cypress integration
* Reuse a single browser session while writing tests

---

## Done

To make those features implemented, consider [sponsoring CodeceptJS](https://github.com/Codeception/CodeceptJS/issues/1462).

* ~GraphQL helper~
* ~Cypress-like Development mode:~
  * ~UI for selecting and executing tests~
* ~[Detox](https://github.com/wix/Detox) integration for React Native and mobile testing~ 
* ~TestCafe integration~
* ~Parallel execution via workers (improves CPU consumation, reporting)~
* ~Mock Request/Response in Puppeteer helper via [PollyJS](https://github.com/Netflix/pollyjs).~
* Update BDD/Gherkin support to Gherkin version 6 specification
  * [See Version 6.0.13](https://github.com/cucumber/cucumber/blob/master/gherkin/CHANGELOG.md#6013---2018-09-25)
