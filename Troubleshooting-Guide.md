# Troubleshooting Guide
If you're having problems, this is a good first place to look! If this guide doesn't help with solving your problems or you don't see your issue here, please reach out in Platform.Bible's Discord Server (maybe in the [dev-standalone-ext](https://discord.com/channels/1064938364597436416/1108113398291497031) channel?). Feel free to suggest additions or edits to this guide when you find new troubleshooting info!

## Application Issues

### Mac ARM (Apple Silicon) application not running - "Platform.Bible Not Opened"

If you download and run a packaged build of Platform.Bible from [a computer running Apple Silicon](https://support.apple.com/en-us/116943), you will likely encounter a warning from Apple's Gatekeeper stating that "Apple could not verify "Platform.Bible" is free of malware that may harm your Mac or compromise your privacy," or something very similar:

<img width="264" height="255" alt="Screenshot 2025-09-25 at 12 48 31 PM" src="https://github.com/user-attachments/assets/969e10f5-a8f3-404a-82c5-3b68b056bc1f" />

Unfortunately, this is the message Apple chose to display for ARM applications that are not signed (including packaged Platform.Bible and Paratext 10 Studio builds which are not code signed). Our releases are signed and should not cause this problem.

#### Manual Solution (Limited)
⚠️ Note: The simple manual approach may not work reliably because it can miss internal components like .dylib files and Python frameworks that also need signing.

If you want to try the manual approach:

```bash
sudo codesign --deep --force --sign - "/Applications/Platform.Bible.app"
```

By running this command you are vouching for the trustworthiness of the app by signing it yourself. However, this may still result in launch failures due to unsigned internal components.

#### Automated Solution (Recommended)

We provide a comprehensive shell script [`run-unsigned-build.macos.sh`](https://github.com/paranext/paranext-core/blob/main/.erb/scripts/run-unsigned-build.macos.sh) that automates the entire installation and signing process. This script:

#### What it does:

- Automatically finds and extracts your downloaded build fiels (`.zip` or `.dmg`)
- Installs the app to your Applications folder
- Performs comprehensive code signing (including all internal components)
- Removes macOS quarantine attributes
- Launches the application
- Opens the log directory for troubleshooting
- Clears old logs (optional)

#### What files it supports:

- Direct `.dmg` files
- `.zip` files containing `.dmg` files (like `app-macos*.zip`)
- Automatically detects Platform.Bible and Paratext builds

#### How to use it:

1. Download the script:

```bash
curl -O https://raw.githubusercontent.com/paranext/paranext-core/main/.erb/scripts/run-unsigned-build.macos.sh
```

2. Make it executable:

```bash
chmod +x run-unsigned-build.macos.sh
```

3. Run it (choose one of these methods):

**Simplest:** If your downloaded file is in `~/Downloads`, just run:

```bash
sudo ./run-unsigned-build.macos.sh
```

The script will automatically find the most recent Platform.Bible or Paratext build file.

**Specify a file:** 

```bash
./run-unsigned-build.macos.sh ~/Downloads/platform-bible-v1.2.3.dmg
```

**Specify a directory:**

```bash
./run-unsigned-build.macos.sh ~/Downloads
```

**Advanced Options:**

```bash
# Don't launch the app after installation
RUN_APP=0 ./run-unsigned-build.macos.sh

# Don't open logs in Finder
SHOW_LOGS_IN_FINDER=0 ./run-unsigned-build.macos.sh

# Don't clear old logs
CLEAR_LOGS=0 ./run-unsigned-build.macos.sh
```

Getting help:

```bash
./run-unsigned-build.macos.sh --help
```

The automated script is strongly recommended because Platform.Bible and Paratext include complex runtime environments (.NET, Python) with many internal components that all require proper signing to avoid launch failures.

### Send/Receive is not working - registration is not set up

If you are using Paratext 10 Studio and see an error in the Send/Receive dialog suggesting you make sure your registration is set up properly, you may need to [set up your Paratext Registry registration info](How-to-make-Send-Receive-work-in-Paratext-10-Studio).

## Renderer/DevTools
Issues found in the renderer or in DevTools

### `Cannot GET /index.html`

![image](https://github.com/paranext/paranext/assets/104016682/8375c29b-b847-4583-82b1-6212d10d5a67)

If you see `Cannot GET /index.html` in the renderer when you start, that could mean a couple of things:

1. You may have deleted some files that are still being imported somewhere in the application. Check your versioning system to check for removed files.
2. You may have tried to import something from a file that isn't available in a certain process. For example, you cannot use a file from `@renderer` in the extension host or in a shared file.

![image](https://github.com/paranext/paranext/assets/104016682/0152c417-2d87-451f-bd95-ae910c64c176)

### Various layout issues

Layout issues can look like a number of different problems:

#### Unknown tabs
![image](https://github.com/paranext/paranext/assets/104016682/97362779-9fa0-4efb-9885-0a6cec7e4d86)

#### No tab loader for tabType 'error'
![image](https://github.com/paranext/paranext/assets/104016682/6f73fce9-fbe8-4e2f-96d7-953e0c03117e)

If your dock layout doesn't seem to be working properly, it can be due to a number of different problems. Layout state is saved in two places, so a full fix usually needs both: [clear localstorage](#clear-localstorage) and [delete the saved window layout](#delete-the-saved-window-layout). Before clearing `localstorage`, though, you may want to save the value of the `dock-saved-layout` key for investigating the cause and reproducing the issue.

### React dev tools don't work in the renderer
If you have having problems getting dev tools to work in the renderer:
1. Follow the directions on https://github.com/facebook/react/tree/main/packages/react-devtools to install the tools globally.
2. Start the dev tools. They will wait for our application to connect.
3. Modify `src/renderer/index.ejs` to add the following line after the `<html>` tag:
```
  <script src="http://localhost:8097"></script>
```
4. Start the application. It should automatically connect to the tools started in step 2.  You should see the tree of React components in the `Components` tab.

![ReactDevTools](https://github.com/user-attachments/assets/9f750741-43ff-4393-80a2-c106719f9fa5)


## Console Output while running the application
Issues found in the console output from `npm start` or running in VSCode


### `Error on papi.fetch! TypeError: fetchOriginal is not a function`

If you see this error, you may not be on a new enough version of Node.js. Please make sure you are at 18.0.0 or higher. You can check your version by running the command `node --version`. We are still looking for why else this happens and what to do to fix it - https://github.com/paranext/paranext-core/issues/229

## Electron Errors
Errors that pop up in a dialog that say "Electron Encountered an Error". For example, the following image shows an electron error:

![image](https://github.com/paranext/paranext/assets/104016682/fe6252f8-43c9-4587-b0c7-605ff3306f88)

### Trying to get client socket `n` but it does not exist

This error can be caused by many things. If it occurs right on startup, it may be that a process crashed. You should check the terminal output to see if a process crashed. This may be caused by getting the builds stood up, or it may be another issue. It would be best to post about this issue in the Discord server if this error occurred not on startup or if it continues happening consistently at startup.

## Console output during builds

### `Uncaught Error Error: EPERM: operation not permitted` on extension file

This is likely a problem with getting the builds stood up. You can just [full restart the application](#restart-the-application-full). Read more about this issue at https://github.com/paranext/paranext-core/issues/186

### `[ImportManager] Cannot read properties of undefined (reading 'at')`

This is likely a problem with how your extension web-view bundle is interacting with [`ImportManager`](https://github.com/UmamiAppearance/ImportManager). Make sure your WebViews are bundling as one file per WebView (should be the case if you forked from the extension template).

You may want to breakpoint at the line that is throwing in `VSCode`, record the value of the `code` variable, record `JSON.stringify(node, null, 2)`, and post about it in the Discord server.

### `UnhandledPromiseRejectionWarning: Error: Emitter is disposed at PapiEventEmitter.assertNotDisposed`

If you see this error one time on starting the program or restarting the extension host but don't see any problems in the program, it is likely caused by some code testing network objects between main and extension host and is not a real issue. If you see this in other contexts or you see problems occurring as a result, please post about it in the Discord server.

### Errors about packages not having certain exports like `platform-bible-react` not exporting `Table`

You may be encountering an issue with certain `npm` versions. If you have `npm` version 9.1.3 or similar, you may want to try [upgrading your Node.js install to LTS](https://nodejs.org/) (as of writing, `18.17.0`). Node.js version 18.13.0 (`npm` version 8.19.3) is also known to work.

### Error committing or running `npm run build:types`: `TypeError [ERR_UNKNOWN_FILE_EXTENSION]: Unknown file extension ".ts" for /Users/<user>/dev/paranext-core/lib/papi-dts/edit-papi-d-ts.ts`

As of 2/22/24, we have [implemented a workaround](https://github.com/paranext/paranext-core/commit/7bb5219a0ffaf200abf9c82f1a95d02f90c74856) to what we know causes this issue ([an incompatibility](https://github.com/TypeStrong/ts-node/issues/1997) between `ts-node` and certain versions of `node`). Following is more detail on what seemed to be happening before our workaround. If you encounter this error for other reasons than due to this incompatibility, please let us know.

<details><summary>Details about the incompatibility between certain versions of `node` and `ts-node`</summary>
<p>

You may be encountering an issue with certain `node` versions. This issue seems to be some incompatibility between `node` and `ts-node` at time of writing. If you have one of the following versions or similar, you may want to try [downgrading your Node.js install to LTS](https://nodejs.org/) (as of writing, `18.17.0`):

- Confirmed not working:
  - node
    - 20.3.0
    - 18.19.0 (comes with npm 10.2.3)
  - npm
    - 10.2.3

[The `ts-node` issue for this problem](https://github.com/TypeStrong/ts-node/issues/1997) is still open as of current writing (12/11/23). If this is not fixed at some point in the relatively near future, we may consider using some of the workarounds mentioned or switching to another TypeScript execution library.

</p>
</details> 

### Error building extension: `Unable to resolve path to module '<some_module_in_core>'  import/no-unresolved`

You may be trying to import a module that you cannot import from `papi.d.ts`. `papi.d.ts` exposes a number of `paranext-core` modules that contain types for you to use in extensions, but these modules cannot actually be imported in extension files. If you are just getting types from one of these core modules (say `'extension-host/extension-types/extension-activation-context.model'` for example), you can add `type` to your import statement to indicate that your import is only for TypeScript to see type imports but should be removed for transpiling the code.

For example, the following import statement will encounter this error:

```typescript
import { ExecutionActivationContext } from 'extension-host/extension-types/extension-activation-context.model';
```

You can add `type` to solve the problem as in the following import statement:

```typescript
import type { ExecutionActivationContext } from 'extension-host/extension-types/extension-activation-context.model';
```

However, importing a function, class, const, or other similar actual JavaScript code from such core modules will not work. You will need to find the equivalent code exposed on the `papi` or use some other method to getting the functionality you are trying to achieve.

For example, an import statement attempting to import functionality from a core module could look like the following:

```typescript
import { openWebView} from 'shared/services/web-view.service';
```

`openWebView` is not available to extensions from this module. You can access this function on the `papi`:

```typescript
import papi from 'papi-backend';

papi.webViews.openWebView(...);
```

## Build Errors

#### Failed to load native binding

If you see the following error while packaging:

```
Module build failed (from ./node_modules/swc-loader/src/index.js):
Error: Failed to load native binding
```

Your `package-lock.json` is probably somewhat malformed. If you have run `npm i` at some point (`node_modules` is populated) then you delete `package-lock.json` and run `npm i` again, it will rebuild the `package-lock.json` with only the packages for your platform and architecture instead of with all the optional dependencies listed for platform-dependent installs (like `@swc/core`, `esbuild`, `@parcel/watcher`). This causes the notorious "Failed to load native binding" error. Though it is generally not recommended to delete `package-lock.json`, if you delete `package-lock.json` and regenerate it in a repo that includes `@swc/core` or other platform-dependent packages, you must then reinstall those platform-dependent packages after deleting `package-lock.json`.

If you encounter this problem with a package, you can run the following commands based on what kind of dependency the package is:

For packages that are direct dependencies (listed in `package.json`):

```
npm i <package-name>@<current-version>
npm run format
```

For packages that are dependencies of dependencies (not listed in `package.json` - e.g. `esbuild` if you use `tsx`):

```
npm i --save-dev <package-name>@<current-version>
npm uninstall <package-name>
npm run format
```

Note: `@swc/core` is currently pinned to a specific version in our repos. If you have a problem with `@swc/core`, run the following instead:

```
npm i --save-dev @swc/core@<current-version> --save-exact
npm run format
```

To determine which packages need to be reinstalled in this way, you can search `package-lock.json` for `optionalDependencies`; all platform-dependent packages should have `optionalDependencies` with various packages listed with various platforms and/or architectures like `@esbuild/android-arm`.

For example, at [one point in time](https://github.com/paranext/paratext-bible-extensions/blob/c3329270470235083641ec0958007e2b5f4511a4/package-lock.json) (the packages and versions may change in the future), `package-lock.json` in `paratext-bible-extensions` was regenerated, so it needed the following to be run to fix its platform-dependent packages:

```
npm i @swc/core@1.13.3 --save-exact;npm i --save-dev @parcel/watcher@2.4.1;npm uninstall @parcel/watcher;npm i --save-dev esbuild@0.25.0; npm uninstall esbuild;npm run format
```

This [problem](https://github.com/npm/cli/issues/4828) may be [fixed](https://github.com/npm/cli/pull/8184) in [npm 11.3.0](https://github.com/npm/cli/releases/tag/v11.3.0) (maybe not delivered until node v24), but note that some report it still doesn't work.

## Common Procedures
Following are some common procedures to take when troubleshooting as referenced in problems listed above.

### Clear `localstorage`

#### Clear `localstorage` in the renderer

If you can access your renderer, perform the following steps:

1. Open devtools (F12)
2. Go to the Applications tab (it may be hidden. You might have to click the >> on the tabs area)
3. Click the dropdown on "Local Storage" in the Storage section
4. Click the url that came out of the dropdown
    - Note: If you don't see anything in the Local Storage table, you need to go back to the Console tab, [quick restart the application](#restart-the-application-quick), and start these steps over again. This is some bug in Electron or some dependency at our current version.
5. Click the clear button
6. Go to the Console tab
7. [Quick restart the application](#restart-the-application-quick)

#### Clear `localstorage` outside the renderer

If you cannot access the renderer, perform the following steps:

1. Go to Electron's user storage folder (On Windows, `%appdata%/Electron`. On Linux, `~/.config/Electron`)
  - Note: to clear `localstorage` in the packaged application, navigate to the `platform-bible` folder instead of the `Electron` folder (On Windows, `%appdata%/platform-bible`. On Linux, `~/snap/platform-bible/current/.config/platform-bible`.)
2. Delete the `Local Storage` folder

### Delete the saved window layout

The dock layout (which tabs are open, how they're docked/floated) and each window's position/size/monitor placement are saved to a file, `window-layouts.json`. If [clearing `localstorage`](#clear-localstorage) doesn't fix a layout problem, delete this file too:

1. Go to Electron's user storage folder (the same folder used in [Clear `localstorage` outside the renderer](#clear-localstorage-outside-the-renderer) — `~/.config/Electron` or `%appdata%/Electron` in development, `platform-bible` instead of `Electron` in a packaged build)
2. Delete `window-layouts.json`
    - You may also see a `window-state.json` file. It only holds window position and size, and it isn't kept up to date, so it's safe to delete if you want a clean window position/size rather than whatever it last recorded.
3. [Full restart the application](#restart-the-application-full)

`localstorage` still holds some layout-related state — a fallback copy of the dock layout, and each tab's own UI state (scroll position, etc.) — so for a layout problem it's usually worth clearing both.

### Restart the Application (Quick)

A quick way to restart the application without having to restart the watchers is to do the following:

1. Open `main.ts` (or any other file used by the main process)
2. At the end of any line, add a space then delete the space (or do any other meaningless "change")
3. Save the file to trigger a restart

If this doesn't fix your issue, you may want to consider [a full restart](#restart-the-application-full).

### Restart the Application (Full)

To perform a full restart, stop running the application and then run `npm stop`. After `npm stop` completes, and start running the application with your preferred method of starting.

### Restart the Extension Host

1. Open `extension-host.ts` (or any other file used only by the extension host)
2. At the end of any line, add a space then delete the space (or do any other meaningless "change")
3. Save the file to trigger a restart

### Restart the renderer

1. Open `web-view.component.tsx` (or any other file used only by the renderer like another component)
2. At the end of any line, add a space then delete the space (or do any other meaningless "change")
3. Save the file to trigger a restart

### Debug a release/packaged build

1. Run the application from the command line, including ``--remote-debugging-port=8315 --remote-allow-origins=http://localhost:8315`` as parameters.
2. Open Chrome and go to ``http://localhost:8315/json/list``. Copy the `id` value from the JSON blob.
3. Open a new tab and go to ``http://localhost:8315/devtools/inspector.html?ws=localhost:8315/devtools/page/<id>``, replacing ``<id>`` with the value copied from the previous step.

### Debug Mode

Debug mode allows you to use Chrome DevTools to inspect the DOM and code as well as to reload the renderer.

#### Run in debug mode in production

To run the packaged production version in debug mode, you must perform the following steps:

1. Package the software in debug mode. In the root folder of the **paranext-core** repo, run `npm run package:debug`.
2. Open a terminal to the directory with the application executable in it:
   * on Windows  `cd .\release\build\win-unpacked`.
   * on Linux  `cd ./release/build/linux-unpacked`.
   * on macOS  `cd ./release/build/osx-unpacked`.
3. Set the debugging environment variable. Run:
   * on Windows PowerShell `$env:ELECTRON_IS_DEV=1`.
   * on Linux and macOS `export ELECTRON_IS_DEV=1`.
4. Run **Platform.Bible** with whatever command-line arguments you want:
   * on Windows `.\Platform.Bible.exe`.
   * on Linux and macOS `./paranext`.
   * Note: you can provide `--logLevel info` to match the log level in development or `--logLevel verbose` to receive even more logs. Also see the [Log file location](#log-file-location).

#### Open Chrome Developer Tools

In Developer Tools, you can inspect the DOM, inspect the code, run various commands, look at local storage, and much more. In debug mode, to open the Developer Tools:
  * on Windows and Linux press _Ctrl+Shift+I_ or _F12_.
  * on macOS press _Cmd+Alt+I_ or _F12_.

#### Inspect the DOM

In Developer Tools, click an element to inspect it. To focus the Element Inspector tool:
  * on Windows and Linux press _Ctrl+Shift+C_.
  * on macOS press _Cmd+Shift+C_.

#### Reload the renderer

To force reload the window:
  * on Windows and Linux press _Ctrl+R_ or _F5_.
  * on macOS press _Cmd+R_ or _F5_.

### Log file location

You may need to read the logs or send them to a developer. Logs are in different locations depending on if you are running in development, your Operating System, and which application you are running. The path is based on [Electron's `userData` path](https://www.electronjs.org/docs/latest/api/app#appgetpathname) with `/logs/main.log` appended. You will find the log file in the following location:

- Running in production (this is common for regular users; either you downloaded the application or you packaged it from source code):
  - Platform.Bible
    - Windows: `%APPDATA%/platform-bible/logs/main.log`
    - Mac: `~/Library/Logs/platform-bible/main.log`
    - Linux: `~/snap/platform-bible/current/.config/platform-bible/logs/main.log`
  - Paratext 10 Studio
    - Windows: `%APPDATA%/paratext-10-studio/logs/main.log`
    - Mac: `~/Library/Logs/paratext-10-studio/main.log`
    - Linux: `~/snap/paratext-10-studio/current/.config/paratext-10-studio/logs/main.log`
- Running in development from the source code (all applications):
  - Windows: `%APPDATA%/Electron/logs/main.log`
  - Mac: `~/Library/Logs/Electron/main.log`
  - Linux: `~/.config/Electron/logs/main.log`