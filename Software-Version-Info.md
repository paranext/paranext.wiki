This table contains important version information about Platform.Bible. You may need this information for various reasons like the following:
- If you want to develop an extension for Platform.Bible, you should check out the Git reference corresponding to the version for which you want to develop your extension. We recommend you develop for the latest released version, _not_ `main`.
- If you intend to create an extension that uses native Node modules, you may need to [build them for the Electron version used by each version of Platform.Bible you intend to support](https://www.electronjs.org/docs/latest/tutorial/using-native-node-modules).

Also see the [Electron version information table](https://www.electronjs.org/docs/latest/tutorial/electron-timelines#timeline) for additional versions like Chrome and Node.

| Platform.Bible Version | Git reference | Paratext 10 Studio Version | [Electron Version](https://www.electronjs.org/docs/latest/tutorial/electron-timelines#timeline) |
|------------------------|---------------|----------------------------|------------------|
| 0.7.0-alpha.0*         | [`main`](https://github.com/paranext/paranext-core)        | 0.5.0-alpha.0*             | ![Dependency Version](https://img.shields.io/github/package-json/dependency-version/paranext/paranext-core/dev/electron) |
| 0.6.1                  | [`v0.6.1`](https://github.com/paranext/paranext-core/tree/v0.6.1)       | 0.4.1                      | 39.8.8 |
| 0.6.0                  | [`v0.6.0`](https://github.com/paranext/paranext-core/tree/v0.6.0)       | 0.4.0                      | 39.8.8 |
| 0.5.0                  | [`v0.5.0`](https://github.com/paranext/paranext-core/tree/v0.5.0)       | 0.3.0                      | 36.5.0 |
| 0.4.0                  | [`v0.4.0`](https://github.com/paranext/paranext-core/tree/v0.4.0)       | 0.2.0                      | 33.4.1 |
| 0.3.0                  | [`v0.3.0`](https://github.com/paranext/paranext-core/tree/v0.3.0)       | 0.1.0                      | 27.3.3 |

\* Indicates this version is latest code and has not been released or finalized. It is unstable. APIs that are added on this version are not guaranteed to exist in any stable release. Information in this row may change prior to this version's release.

If you need to see the version/state of all inputs into a particular build of Paratext 10 Studio, see [the Paratext 10 Studio README](https://github.com/paranext/paratext-10-studio?tab=readme-ov-file#rebuilding-a-specific-version-of-paratext-10-studio) for details. Since Paratext 10 Studio includes extensions from multiple repositories in addition to the Platform.Bible core repository, it can be hard to track down all the inputs without following the README.