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
| Jest      | 29.5.0  | Couldn't be used with Vite, but still recommended for webpack-based apps. Jest may work with vue-jsx, when it works with `.ts` files rather than `.vue` ones (example - [`naive-ui`](https://github.com/tusen-ai/naive-ui/blob/main/jest.config.js)) |
| [Vue3-jest](https://github.com/vuejs/vue-jest) | 29.2.4 | Seem to build `.vue` files for Jest |

From these all, we select `vitest` + `@vue/test-utils` due to the absence of any other alternatives


## jsdom or happy-dom

There are several utilits, which may be used for mounting: [jsdom](https://www.npmjs.com/package/jsdom) and [happy-dom](https://www.npmjs.com/package/happy-dom) are the most common. jsdom is a mor classical an popular library, while happy-dom named a bit faster

### NP benchmark with 953 tests from 113 test files

| env                | timing |
|--------------------|--------|
| node 16, jsdom     | `Duration  61.43s (transform 29.78s, setup 4ms, collect 289.00s, tests 47.14s, environment 31.48s, prepare 9.19s)` |
| node 16, happy-dom | `Duration  60.65s (transform 31.10s, setup 1ms, collect 273.71s, tests 68.54s, environment 9.63s, prepare 34.78s)` |
| node 18, jsdom     | `Duration  62.38s (transform 29.75s, setup 8ms, collect 272.24s, tests 51.99s, environment 33.40s, prepare 7.22s)` |
| node 18, happy-dom | `Duration  54.42s (transform 29.89s, setup 2ms, collect 201.10s, tests 57.89s, environment 10.30s, prepare 7.86s)` |

As it can be seen, the time difference is low (less than 20%), so the more reliable tool was selected for this case

## How much should I test?

To identify, what should be tested, the test coverage is used.

Usually we use `istanbul` coverage, because it is more precise and detailed.
The `istanbul` format contains the following metrics:

- Statement coverage
- Branch coverage
- Function coverage 
- Line coverage 
- Uncovered Lines

A good description of these metrics may be found here: https://stackoverflow.com/a/36697606/9154188 

To preview a beautiful version of the coverage report, in config we generate report as `html`, which could be found in: `/coverage/index.html`

The good threshold for coverage is 80% for all the criteria (you should be especially careful with branch coverage)

## How can we speed up the testing process?

1. Use `shallowMount` and `stubs` for large nested components
2. Mount the component as rare, as possible
