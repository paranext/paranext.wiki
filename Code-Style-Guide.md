## JavaScript-specific guidelines

- **Prefer truthy/falsy checks over coerced `null` checks**: Prefer `!variable` over `variable == null` unless we specifically need to check `variable === undefined || variable === null` (such as if 0 or a string is an option). We generally will not need this specificity since we are using TypeScript to help with types at compile time.
- **Explain rule exceptions**: If you disable a rule for a line or a file, explain in a comment above the rule why you decided to make the exception. That way, code reviewers and future developers can see why you disabled the rule and aren't left wondering if they should re-enable the rule and refactor your code.
  - For example, with `no-restricted-syntax`, `for...of` is a disabled syntax. [There is much discussion](https://github.com/airbnb/javascript/issues/1271) around if this should be disabled. In most cases, you can use some kind of function to 'loop' over the object instead of using this syntax, but there are good uses in some cases. For example, if you want to loop over a `Map`'s `entries()`, you don't want to have to destructure into an array and then `.forEach()` over that array (like `[...new Map().entries()].forEach()`) because that iterates twice for no good reason. Additionally, you can await promises and not continue the loop if you use a loop instead of a 'looping' function.
- **Include Type Declarations when relevant**: When you are working with objects that have a known type that is used in multiple locations, use a type and specify the type on that object. For example, if you have `const connectionInfo = { clientId: 3 };`, then you use that kind of object in many places, it is best to go ahead and make a `type` for that object and use that type in all the places it is relevant like `const connectionInfo: ConnectionInfo = { clientId: 3 };`. That way, if you add required fields to the `ConnectionInfo` type, you will know you need to add more fields at this line. If, however, you are just using an object inside one function or something, you do not necessarily need to create a type. Please use discretion.
- **Clear variable names**: Use descriptive names for variables to help people to read the code better. Follow normal naming conventions such as the following:
  - Functions/Methods: use verbs at the start like `getClientId` or `checkStatus`
  - Booleans: use status words like `didFinish`, `isInitialized`, or `hasPolicy`
- **Use comments to help others to read the code**: Do not state exactly what every line does with comments where it is obvious, but include the overall purpose and meaning of code with comments, especially where it does not seem to be readily apparent. We want people to be able to read our code later without too much trouble.
- **Prefix boolean variable names** with `is` or `has`, e.g. `isConnected`, which makes them easier to spot and read nicer especially in conditionals.

## Class Declaration Order

When creating or adding to a class, please conform to the following ordering:

1. Interface properties
2. Public properties
3. Private properties
4. Interface methods
5. Public methods
6. Private methods

*Note: you can deviate from this order for very small accessors and other code that is very closely related to other code that is in a specific section.