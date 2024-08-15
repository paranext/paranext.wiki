To set up Paratext 10 Studio for using Send/Receive (for now - will likely improve in https://github.com/paranext/paranext-core/issues/971):

Get Paratext Registry access:
- Production: https://registry.paratext.org/
- Development: https://registry-dev.paratext.org/

Set up Paratext Registry registration info on Windows:
1. Install Paratext 9
2. Enter your registration information in Paratext 9

Set up Paratext Registry registration info on Mac or Linux:
1. Install Mercurial (Ubuntu: run `sudo apt-get install mercurial`)
2. Choose one of the following:
    - Copy `InternetSettings.xml` and `RegistrationInfo.xml` from a Windows machine that has already set up registration information in Paratext 9 from the Windows directory `%localappdata%/Paratext95` to the Mac or Linux directory `~/.local/share/Paratext95`
    - Create your own `~/.local/share/Paratext95/InternetSettings.xml` and `~/.local/share/Paratext95/RegistrationInfo.xml` based on the templates below.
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