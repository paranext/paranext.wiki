Send/Receive may not work in Paratext Studio without some setup. 
1. An account on the Paratext Registry,
2. Create registration files
	- with Paratext 9 or
	- with a template file,
3. Place registration files where Paratext 10 Studio expects them, and
4. Install Mercurial

This process will likely improve after [#971](https://github.com/paranext/paranext-core/issues/971). Users who already have Send/Receive working in Paratext 9 can skip to [Step 3](#3-place-registration-files-on-your–computer). 

## 1. Get a Paratext Registry account

Follow Paratext 9's [registration instructions](https://paratext.org/registration/), either on the
- [Paratext Registry](https://registry.paratext.org/) or the
- [Paratext Registry (development)](https://registry-dev.paratext.org/)

## 2a. Create registration files with Paratext 9 

Step 1–2 are already done for people who already have Paratext 9 Send/Receive working on a Microsoft Windows computer.

1. Install Paratext 9
2. Enter registration info in Paratext 9
3. If you're running Paratext 10 Studio on the same computer, you're done. 
4. Otherwise, copy these registration files for use on your Paratext 10 Studio computer in Step 3:
    * `%localappdata%/Paratext95/InternetSettings.xml` and 
    * `%localappdata%/Paratext95/RegistrationInfo.xml`

## 2b. Create registration files with a template
Create your own registration files based on these templates.

`RegistrationInfo.xml` template:

```xml filename="RegistrationInfo.xml"
<?xml version="1.0" encoding="utf-8"?>
<RegistrationData>
  <Name>YOUR-NAME</Name>
  <Code>YOUR-PARATEXT-REGISTRATION-CODE</Code>
  <Email>YOUR-EMAIL@EXAMPLE.COM</Email>
  <SupporterName />
</RegistrationData>
```
 
`InternetSettings.xml` template:

```xml filename="InternetSettings.xml"
<?xml version="1.0" encoding="utf-8"?>
<InternetSettingsMemento>
  <SelectedServer>Development</SelectedServer>
  <PermittedInternetUse>Enabled</PermittedInternetUse>
  <ProxyPort>0</ProxyPort>
</InternetSettingsMemento>
```

Replace,  `YOUR-NAME`, `YOUR-PARATEXT-REGISTRATION-CODE` , and `YOUR-EMAIL@EXAMPLE.COM` with your information from the Paratext Registry.

#### Configuration Options
 - Change the value of `<SelectedServer>` to `Production` if you want to use the production server.
  - Choose a value from `Enabled`, `VpnRequired`, `Disabled`, and `ProxyOnly` for `<PermittedInternetUse>`.

## 3. Place registration files on your computer

If you’re running Paratext 9 with on the same computer as Paratext Studio, you’re done. Paratext Studio knows where to find Paratext 9's registration files.

Otherwise, place the registration files from Step 2 in locations where Paratext Studio expects them.

On Windows
*  `%localappdata%/Paratext95/InternetSettings.xml` and 
* `%localappdata%/Paratext95/RegistrationInfo.xml`

On macOS
* `~/Library/Application Support/Paratext95/InternetSettings.xml` and 
* `~/Library/Application Support/Paratext95/RegistrationInfo.xml`

On Linux
* `~/.local/share/Paratext95/InternetSettings.xml` and 
* `~/.local/share/Paratext95/RegistrationInfo.xml` 


## 4. Install Mercurial 
Mercurial is the revision control tool used by Send/Receive.  We recommend version [4.8.2](https://www.mercurial-scm.org/release/windows/Mercurial-4.8.2-x64.exe), but versions 4.3–6.1.4 should all work.

[Download Mercurial](https://wiki.mercurial-scm.org/Download) and install it.  
Then make sure Paratext 10 Studio can find it.

#### Windows
Mercurial is installed at an expected location by Paratext 9.  
If you choose not to install Paratext 9, install Mercurial or TortoiseHG directly.

#### Linux
Install Mercurial or TortoiseHG with the above guide or a package installer
```
sudo apt-get install mercurial            # Ubuntu
```

#### macOS
Install Mercurial or TortoiseHG with the above guide or with Homebrew
```
brew install mercurial                    # Get Mercurial with Homebrew, or
```
```
brew install tortoisehg                   # Get TortoiseHG with Homebrew
xattr -c /Applications/TortoiseHg.app     # Disable quarantine
```
On Apple Silicon (M1–4), you may [need to disable Gatekeeper's quarantine](https://github.com/paranext/paranext/wiki/Troubleshooting-Guide#application-issues)—assuming you trust TortoiseHg. 

#### Expected installation paths
Paratext Studio will look for Mercurial at selected paths.

Windows
  * `C:/Program Files/Mercurial/hg.exe` or
  * `C:/Program Files/Paratext 9/Repository/HgResources/Mercurial/hg.exe` or 
  * `C:/Program Files/TortoiseHg/hg.exe`

Linux and macOS
* `/usr/bin/hg` or
* `/usr/local/bin/hg` or 
* `/opt/local/bin/hg` or
* `/Applications/TortoiseHg.app/Contents/MacOS/hg`

If you install Mercurial in a different location, you may need to 
* create a softlink to an expected location, or
* specify the path in setting "Mercurial Config → Mercurial (hg) Executable Path" (`platform.hgExecutablePath`).