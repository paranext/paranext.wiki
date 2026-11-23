Platform.Bible runs extension code in a partially sandboxed environment to promote user safety. One feature of this sandbox is that the application provides certain modules for extensions to import and prevents extensions from importing any other modules. Just like in any other JavaScript context, extensions can bundle any package or module supported by bundlers like webpack into their deliverable code. However, these bundled modules are also restricted to the extension's sandboxed environment. As such, the only packages that will not work properly in Platform.Bible are ones that require usage of features restricted by the sandbox and have no way to substitute that functionality with something else that works properly in the sandbox. Decisions are made regarding which modules to provide and not to provide based on the following criteria.

## Criteria for approved modules

All modules Platform.Bible provides must align with the following criteria. Not all possible modules have been considered thoroughly, and only those which have been considered thoroughly are provided for extensions to import. If you would like your code to be able to import a specific module that you cannot bundle into your code, let us know, and we will consider the module.

### Security

Platform.Bible aims to prevent extensions from performing certain potentially unsafe actions on users' machines without permission including the following:

- access arbitrary files on the file system
- execute code outside the extension host sandbox
- execute unintended arbitrary code
- access data from the application or other extensions in a way that was not intended by those other parties
- access the internet when the application does not allow doing so

Modules that provide any of these abilities will not be provided or will have parts providing this functionality removed.

### Common Functionality

If a package contains functionality that is very likely to be used many times by many extensions, it may be worth including for distribution. These packages generally revolve around specific UI capabilities and Bible Translation functionality.

## Findings regarding various modules

Following are conclusions from investigations around certain modules and whether they should be provided or disallowed.

Note that the versions of all modules provided are the versions of those modules bundled into the application. For version specifics, see the [`package.json`](https://github.com/paranext/paranext-core/blob/main/package.json) for the version of the application you are running. If your extension needs a specific or stable version of a package, you can bundle it into your extension's code instead of using the version provided by Platform.Bible (in the template, remove the package from the webpack [`externals`](https://github.com/paranext/paranext-extension-template/blob/main/webpack/webpack.config.base.ts#L32)).

### Common imports

Platform.Bible provides some modules for importing both in the frontend and the backend. The following modules have been determined to be safe and provide useful functionality for extensions:

- [`@papi/core`](https://paranext.github.io/paranext-core/papi-dts/modules/_papi_core.html)
- [`@sillsdev/scripture`](https://www.npmjs.com/package/@sillsdev/scripture)
- [`platform-bible-utils`](https://paranext.github.io/paranext-core/platform-bible-utils/index.html)

### Extension entry file imports

Every extension's entry file (usually named `main.ts` in source and `main.js` when bundled) is imported and run from the extension host, so the code runs in Node.js. Normally, JavaScript code running in Node.js can import [Node's built-in modules](https://nodejs.org/api/modules.html#built-in-modules) ([list](https://github.com/sindresorhus/builtin-modules/blob/main/builtin-modules.json)) as well as other code files from the project and from installed packages. However, extensions' entry files can only import [certain modules](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#restrictions).

#### Built-in modules

The following built-in modules have been determined to be safe and provide useful functionality for extensions' entry files:

- `crypto`

The following built-in modules are known to have disallowed functionality and are intentionally blocked:

- `fs` - provides arbitrary file system access. See `papi.storage` for alternative
- `sqlite` - provides arbitrary file system access. See `papi.database` for alternative
- `http` and `https` - provides access to the internet and have not yet been monkey-patched for internet access control. Use `fetch` as alternative
- `child_process` - allows executing code outside the extension host sandbox. See `createProcess` on `elevatedPrivileges` for alternative
- `util` - `getCallSites` and `inspect` could provide unintended access to other parties' data. May be safe otherwise

Let us know if you need some functionality found in these or other modules, and we may be able to help.

Note that extensions can include polyfills of built-in modules as desired (in webpack, use [`resolve.fallback`](https://webpack.js.org/configuration/resolve/#resolvefallback)). However, some of these polyfills use functionality only available in the browser (in WebView code) or use functionality that is blocked in the extension sandbox environment.

#### Other entry file imports

Platform.Bible provides some modules for importing in the backend that are not built in. The following modules have been determined to be safe and provide useful functionality for extensions' entry files:

- [`@papi/backend`](https://paranext.github.io/paranext-core/papi-dts/modules/_papi_backend.html)

#### How the entry file is loaded

The extension host reads the file named by your manifest's `main` and runs it with its own `module`, `exports` and `require`, rather than through Node's module loader. This means:

- **`main` must name the built `.js` file exactly**, for example `"main": "src/main.js"`. Node's resolution is not applied: a path without the `.js` extension, a folder, `index.js`, and your `package.json` `main` are not used. If the file can't be read, the error says so.
- **The entry file must be CommonJS** (`module.exports`, `exports`, or `exports.default`), which the extension template's webpack output already is. A file using ES module `import`/`export` syntax fails to load.
- **`require` only returns the modules listed on this page.** `require.resolve`, `require.cache` and `require.main` don't exist, and `module` is a plain `{ exports }` object.
- **Dynamic `import()` is rejected**, including `import()` of an allowed module. Use `require`.

#### Code built from strings

`eval`, `new Function(...)` and the constructors of async, generator and async generator functions throw in the extension host. A bundled library that compiles code from strings at runtime won't run there. Some template engines and schema validators do this. Look for an option that avoids it (often called a "CSP-safe" or "precompiled" mode).

#### Other limits

- Some `process` members that load modules or native code, or reach the host's files, throw or are removed: `process.getBuiltinModule`, `binding`, `dlopen`, `loadEnvFile` and `execve` throw, `process.mainModule` is `undefined`, and `process.stdin` is an empty stream.
- `papi.logger` has only the logging methods (`error`, `warn`, `info`, `verbose`, `debug`, `silly`, `log`); electron-log's settings, such as `transports`, are not available.

These limits are part of an in-process sandbox, not a hard boundary. See the [Security Guide](https://github.com/paranext/paranext-core/blob/main/.context/standards/Security-Guide.md) for how they are enforced and what is known to remain open.

### WebView file imports

Platform.Bible provides some modules for importing in the frontend. Because browsers do not provide built-in modules in the same way Node.js does, there are no built-in modules to mention as being [restricted](https://github.com/paranext/paranext-extension-template/wiki/Extension-Anatomy#restrictions-1). As in normal browser development, WebViews can include polyfills of built-in modules as desired (in webpack, use [`resolve.fallback`](https://webpack.js.org/configuration/resolve/#resolvefallback)), and they will work as long as they do not depend on functionality that is blocked in the WebView sandbox environment.

The following modules have been determined to be safe and provide useful functionality for WebViews:

- [`react`](https://www.npmjs.com/package/react)
- [`react/jsx-runtime`](https://www.npmjs.com/package/react)
- [`react-dom`](https://www.npmjs.com/package/react-dom)
- [`react-dom/client`](https://www.npmjs.com/package/react-dom)
- [`@papi/frontend`](https://paranext.github.io/paranext-core/papi-dts/modules/_papi_frontend.html)
- [`@papi/frontend/react`](https://paranext.github.io/paranext-core/papi-dts/modules/_papi_frontend_react.html)
- [`platform-bible-react`](https://paranext.github.io/paranext-core/platform-bible-react/index.html) - Note that this is not currently being used in extensions based on the template. Rather, the extensions bundle the module into their code in order for the CSS to apply to their WebView's `iframe` when they import the module.

See [this thread in the Platform.Bible Discord](https://discord.com/channels/1064938364597436416/1353538042836811866/1353745513136263208) for more considerations regarding whether to provide certain packages for extensions to import.