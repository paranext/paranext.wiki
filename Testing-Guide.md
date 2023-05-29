How to test can be found in each README:
* [Core Testing](https://github.com/paranext/paranext-core#testing).

# General Style Guidelines

* DO make it obvious what the SUT (Software Under Test) is.
  * If the test is not too complicated, the 3 sections of setup (arrange), SUT (act), and checks (assert) can be separated by new lines.
  * Another option is to comment above the line where the SUT is called with `// SUT`.

* DO follow [Unit testing best practices](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices).
  * Although the above is written for C#, the principles can be applied to any language.