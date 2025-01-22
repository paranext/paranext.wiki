Some users may find that not everything works properly in Linux without some additional setup. In order to enable all the features of Platform.Bible on Linux, follow these instructions.

# Install a Keyring service

Some Linux installations may not come with a keyring service. Installing a keyring service provides the following features:

- Encryption services with `papi.dataProtection` so extensions can store user data securely

Follow these instructions to install a keyring service `kwalletmanager`:

1. `sudo apt install kwalletmanager`
2. Run `kwalletd5 &` (ongoing; must open a new terminal to continue)
3. Run Platform.Bible with the command-line argument `--password-store="kwallet5"`. kwalletmanager will open and ask the user to set up a wallet for the keys. The classic option is the only one that worked for me; seemed there were more services or something needed for the newer option. I had to set a password for the classic option.

Note that you will need to follow steps 2 and 3 every time you want Platform.Bible to have access to the keyring service.

Please see [Electron's `safeStorage` documentation](https://www.electronjs.org/docs/latest/api/safe-storage) for more information. Please inform us if you have additional information to make this process easier. Additional links related to the topic for those who want to investigate:
- [\[Bug\]: Safestorage detection fails on linux outside of predefined desktop environments · Issue #39789 · electron/electron](https://github.com/electron/electron/issues/39789)

# Desktop Integration

You can integrate the AppImage into the desktop. Setting up desktop integration provides the following features:

- URI Handling so any extensions that use this feature work properly
- Application shortcut on your desktop

This tutorial assumes you are using an XDG-based desktop. Additionally, this tutorial only integrates with the desktop for the current user.

## Prerequisites

If you do not have them, install `xdg-utils` and `desktop-file-utils`:

```
sudo apt install xdg-utils desktop-file-utils
```

## Method 1: Manual Desktop Integration

1. Run `Platform.Bible-x.x.x.AppImage --appimage-extract`
2. Find the `platform-bible.desktop` file in the `squashfs-root` folder
3. Open it and change `AppRun` in the `Exec` command to the absolute path to the AppImage file
    - e.g. `/home/username/Applications/Platform.Bible-0.3.0.AppImage`
4. Run `xdg-desktop-menu install /path/to/squashfs-root/platform-bible.desktop`
5. Run `xdg-icon-resource install /path/to/squashfs-root/platform-bible.png --size 512`
6. If you are using a browser that runs in snap, run `update-desktop-database ~/.local/share/applications`

## Method 2: AppImageLauncher

1. [Install AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher/wiki/Install-on-Ubuntu-or-Debian)
2. Open `Platform.Bible-x.x.x.AppImage`, and AppImageLauncher should integrate the AppImage into the desktop automatically
3. You may safely uninstall AppImageLauncher if desired: `sudo apt remove appimagelauncher`
    - Note: sometimes, we experienced that AppImageLauncher properly integrated the AppImage but then prevented the AppImage from opening after that. Uninstalling AppImageLauncher solved the problem.

## Explanation

This process places the `.desktop` file for Platform.Bible (the file containing instructions on how to run it) in `~/.local/share/applications` and the icon in `~/.local/share/icons`, the places XDG-based desktops look to find applications. Additionally, XDG looks in `~/.local/share/applications` to determine what custom URL protocols are available for use. Browsers that run in snap require an additional file to contain custom URL protocol information in order to work, so this process also adds Platform.Bible's custom URL protocol information to the `~/.local/share/applications/mimeinfo.cache` file.