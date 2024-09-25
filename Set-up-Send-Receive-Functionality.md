To set up Paratext 10 Studio for using Send/Receive (for now - will likely improve in https://github.com/paranext/paranext-core/issues/971):

## Get Paratext Registry access

- Production: https://registry.paratext.org/
- Development: https://registry-dev.paratext.org/

## Set up Paratext Registry registration info on your computer

Please choose one of the following options to set up your computer to use Send/Receive in Paratext 10 Studio.

### Using Paratext 9 (Windows only):

1. Install Paratext 9
2. Enter your registration information in Paratext 9

### Set up Paratext Registry registration info not using Paratext 9:

1. Install Mercurial (4.3 - 6.1.4; 4.8.2 recommended)
    - Detailed installation instructions at https://wiki.mercurial-scm.org/Download
    - Direct download links
      - Windows: https://www.mercurial-scm.org/release/windows/Mercurial-4.8.2-x64.exe
        - Default installation path: `C:/Program Files/Mercurial/hg.exe` (or `C:/Program Files/Paratext 9/Repository/HgResources/Mercurial/hg.exe` or `C:/Program Files/TortoiseHg/hg.exe`)
      - Ubuntu: run `sudo apt-get install mercurial`
        - Default installation path (for all Linux): `/usr/bin/hg` (or `/usr/local/bin/hg` or `/opt/local/bin/hg`)
      - Mac: https://www.mercurial-scm.org/release/tortoisehg/macos/TortoiseHg-5.3.2-mac-x64-qt5.dmg
        - Default installation path: `/Applications/TortoiseHg.app/Contents/MacOS/hg` (or `/usr/bin/hg` or `/opt/local/bin/hg`)
        - Note: on an ARM (Apple Silicon) Mac, you may need to run `xattr -c /Applications/TortoiseHg.app` to disable Gatekeeper's quarantine if you trust TortoiseHg. [More info](https://github.com/paranext/paranext/wiki/Troubleshooting-Guide#application-issues)
    - Note: if you install Mercurial in a different location than these paths, you may have to specify the path using the setting "Mercurial Config -> Mercurial (hg) Executable Path" (`platform.hgExecutablePath`)
2. Set up `InternetSettings.xml` and `RegistrationInfo.xml`:
    - These files are in the following directories:
      - Windows: `%localappdata%/Paratext95`
      - Linux: `~/.local/share/Paratext95`
      - Mac: `~/Library/Application Support/Paratext95`
    - Choose one method to set up these files:
      - Copy `InternetSettings.xml` and `RegistrationInfo.xml` from a Windows machine that has already set up registration information in Paratext 9 from the Windows directory `%localappdata%/Paratext95` to the appropriate directory on your computer.
      - Create your own `InternetSettings.xml` and `RegistrationInfo.xml` in the appropriate directory on your computer based on the templates below.
        - Change `SelectedServer` to `Production` if you want to use the production server.
        - Choose between `Enabled`, `VpnRequired`, `Disabled`, and `ProxyOnly` for `PermittedInternetUse`

Sample `InternetSettings.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<InternetSettingsMemento>
  <SelectedServer>Development</SelectedServer>
  <PermittedInternetUse>Enabled</PermittedInternetUse>
  <ProxyPort>0</ProxyPort>
</InternetSettingsMemento>
```

Sample `RegistrationInfo.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<RegistrationData>
  <Name>Your Name</Name>
  <Code>YourParatext9RegistrationCode</Code>
  <Email>YourEmailAddress@example.com</Email>
  <SupporterName />
</RegistrationData>
```