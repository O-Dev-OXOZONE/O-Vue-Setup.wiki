## Why do we even unit-test

1. Tests run faster, then you click in the browser, so it **reduces the testing time of the developer**
2. Tests may cover **many test cases in one time**: with `it.each` syntax, you can cover many branches to be tested without code duplication
3. When you **refactor** (and we do this in our projects), there is always a risk of unexpected changes in functionality, which may even affect the end-users
4. Even a small boolean-based logic may sometimes be confusing for developer, so the tests are the **self-check** mechanism
5. Tests also work as a **documentation**. For instance, you write a package with some logic and tests may help someone to understand, whow to use the functions.

## Vue & vite unit-test tools

Vue [suggests](https://vuejs.org/guide/scaling-up/testing.html#recommendation) several unit-test tools to test the components

| tool      | version | description |
|-----------|---------|-------------|
| Vitest    | 0.32.2  | used in NP, puar integration with IDE, strainge issues with mocking of global instances such as router |
| Peeky     | 0.14.2  | last update - Sep 25 2022, low number of contributors and sponsors -> project seem to be dead          |
| vite-jest | 0.1.4   | dead repo |
| Jest      | 29.5.0  | Questionary usage with vite - TODO - check |

