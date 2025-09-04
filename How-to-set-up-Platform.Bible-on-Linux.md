Some users may find that not everything works properly in Linux without some additional setup. In order to enable all the features of Platform.Bible on Linux, follow these instructions.

# Snap-based installations

Currently for Linux,
[Paratext 10 Studio](https://studio.paratext.org/)
and [Platform.Bible](https://platform.paratext.org/)
are installed via `snap`.
The snaps, called [`paratext-10-studio`](https://snapcraft.io/paratext-10-studio)
and [`platform-bible`](https://snapcraft.io/platform-bible),
are published from the Snap Store by the [Paratext Team](https://snapcraft.io/publisher/paratext-team).

This document assumes you are installing `platform-bible`, but very similar instructions work for `paratext-10-studio`.

Page https://snapcraft.io/platform-bible gives distribution-specific instructions.

## Give Platform.Bible permission to securely store data

_(Not yet supported in snaps platform-bible 0.4.0 and before, nor in paratext-10-studio 0.2.0 and before.)_

After initial installation, you must give Platform.Bible permission to encrypt data,
by allowing it access to your operating system's password storage facilities.
(See section 'How secrets are stored' for details.)

(If this is not done, you will run into errors about encryption not being available.)

Do this by running
```bash
sudo snap connect platform-bible:password-manager-service
```

# How secrets are stored

Platform.Bible can encrypt user data,
and allows extensions to encrypt user data using the `papi.dataProtection` service.

The encryption is done using a new secret key that Platform.Bible automatically creates,
which it stores in a _keyring_ or _wallet_ (as it is often called).
Therefore, while running the application,
you can be asked to 'unlock' or 'open' that keyring or wallet.

For this you either use your Linux user password (for GNOME-like systems)
or a wallet-specific password (for KDE-like systems).

**Access to the secret key is crucial** to avoid losing access to encrypted user data.
Therefore, the following section describes the various Linux keyring/wallet/encryption services,
how and where they store the secret key, and how you can choose a different service.

Under the hood, encryption is done using a feature of Platform.Bible's platform (Electron) called
[safeStorage](https://www.electronjs.org/docs/latest/api/safe-storage).

In many cases, Electron automatically uses
the keyring/wallet/encryption service of your operating system and desktop environment.

Therefore you should not need to do anything special
"\[w\]hen the desktop environment is `X-Cinnamon`," like on Wasta Linux,
"`Deepin`, `GNOME`," like on Ubuntu, "`Pantheon`, `XFCE`, `UKUI`, `unity`",
or "`kde4`" or "`kde5`" or "`kde6`".
(Source: Electron documentation for
[safeStorage.getSelectedStorageBackend()](https://www.electronjs.org/docs/latest/api/safe-storage#safestoragegetselectedstoragebackend-linux).)

## Which keyring service are you using?

Per current 'safeStorage' documentation, _KWallet_ is used on KDE-based systems,
and on all others GNOME libsecret is used.
If you need to override that choice, you can use one of the following command-line options:

| Keyring service | Command-line option to explicitly choose this service | Platforms on which this service is default |
| --------------- | ----------------------------------------------------- | ------------------------------------------ |
| GNOME libsecret | `--password-store=gnome-libsecret`                    | systems based on `X-Cinnamon` (e.g., Wasta), `Deepin`, `GNOME` (e.g., Ubuntu), `Pantheon`, `XFCE`, `UKUI`, `unity` |
| KWallet 4       | `--password-store=kwallet`                            | systems based on KDE 4                     |
| KWallet 5       | `--password-store=kwallet5`                           | systems based on KDE 5                     |
| KWallet 6       | `--password-store=kwallet6`                           | systems based on KDE 6                     |

_Note._  Be very careful in switching to a different `--password-store`:
'safeStorage' then creates and uses a new key,
which cannot be used to decrypt information that was encrypted before you switched.
You _should_ be able to make things work again,
by copying the secret key from the old to the new `--password-store`,
using the details from the sections below.

## GNOME libsecret, and Seahorse

When GNOME libscret is used, you can use the application
[Seahorse or 'Passwords and Keys'](https://help.gnome.org/users/seahorse/stable/)
to view, copy, backup, and restore the secret key.
There are also command line tools available.

_(The following is what we think happens.  Feedback welcome.)_

The 'safeStorage' password is created in the default keyring.

It is a password with description 'Chromium Safe Storage',
and 'app\_id' set to the application name, so `platform-bible`.

(This implies that `platform-bible` and `paratext-10-studio` *cannot* decrypt each others encrypted data.)

## KWallet, and KWalletManager

When KWallet is used, you can use the application KWalletManager,
e.g. [kwalletmanager5](https://apps.kde.org/kwalletmanager5/),
to view, copy, backup, and restore the secret key.
There are also command line tools available.

_(The following is what we think happens.  Feedback welcome.)_

The 'safeStorage' password is created in the default wallet.
This is either the wallet configured in file `~/config/kwalletrc` section `[Wallet]` setting `Default Wallet`,
or else it is the wallet called "kdewallet".

In folder 'Chromium Keys', it is a password with description 'Chromium Safe Storage'.

_(However, there seems to be no indication or tag which Electron application it is for?
So what happens if `platform-bible` and `paratext-10-studio` are used on the same system?
We do not know.)

## How to use KWallet on a non-KDE system

Some Linux installations may not come with a keyring service.
Or you may want to use KWallet on a Cinnamon-based Linux distribution like Wasta,
or on a GNOME-based system like Ubuntu.

Follow these instructions to install a keyring service `kwalletmanager`:

1. `sudo apt install kwalletmanager`
> In [Wasta Linux](https://wastalinux.org/), it appears that [the `kwalletmanager` package](https://apps.kde.org/kwalletmanager5/) assumes some `gtk`-related packages have already been installed without explicitly calling them out as dependent packages. If you see errors like `Failed to load module "canberra-gtk-module"`, you will need to install more `gtk` support packages for `kwalletmanager` to run properly.

Run command below to install missing packages for WASTA

`sudo apt-get install appmenu-gtk2-module appmenu-gtk3-module`

`sudo apt-get install --reinstall libcanberra-gtk-module`

2. Run `kwalletd5 &` (ongoing; must open a new terminal to continue)
3. Run Platform.Bible with the command-line argument `--password-store="kwallet5"`. kwalletmanager will open and ask the user to set up a wallet for the keys. The classic option is the only one that worked for me; seemed there were more services or something needed for the newer option. I had to set a password for the classic option.

Note that you will need to follow steps 2 and 3 every time you want Platform.Bible to have access to the keyring service.

## Feedback welcome

Finally, note that the information in this section is based on
[Electron's `safeStorage` documentation](https://www.electronjs.org/docs/latest/api/safe-storage), 
and the documentation for the encryption services it supports, together with our own tests and experiments.

Please inform us if you have additional information to make this process easier.

Additional links related to the topic for those who want to investigate:
- [\[Bug\]: Safestorage detection fails on linux outside of predefined desktop environments · Issue #39789 · electron/electron](https://github.com/electron/electron/issues/39789)
