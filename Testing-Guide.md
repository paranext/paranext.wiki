How to test can be found in each README:
* [Core Testing](https://github.com/paranext/paranext-core#testing).

# General Style Guidelines

* DO make it obvious what the SUT (Software Under Test) is.
  * If the test is not too complicated, the 3 sections of setup (arrange), SUT (act), and checks (assert) can be separated by new lines.
  * Another option is to comment above the line where the SUT is called with `// SUT`.
* DO follow [Unit testing best practices](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices).
  * Although the above is written for C#, the principles can be applied to any language.
* DO use the [naming conventions](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices#naming-your-tests) in the best practices link above for C# unit tests.
  * For TS unit tests, use Jest `test` blocks for simple tests and `describe` and `it/test` blocks for tests that need more organizational structure. See [here for when to use each](https://webtips.dev/webtips/jest/describe-vs-test-vs-it) and [here for naming conventions](https://prowe214.medium.com/unit-tests-more-readable-describe-it-statements-in-protractor-jasmine-3810b07a6ac5).
* DO make sure tests fail as well as pass.
  * One option to verify is to change code in the implementation to make sure the test can actually fail. A test that always passes is useless.
  * Using [TDD (Test Driven Development)](https://www.browserstack.com/guide/what-is-test-driven-development) when possible will help with this.
* DO add unit tests, in this early stage of developemnt, if it speeds up your development or makes a critical part of the code more robust.