Send/Receive should work fine out-of-the-box if you already have Paratext 9 installed and registered on the same machine as Paratext 10 Studio.



Everyone else will need to do some setup:
1. Have or create an account on the Paratext Registry,
2. Set up Paratext Registration in Paratext 10 Studio
3. Install Mercurial

Users who already have Send/Receive working in Paratext 9 on a different computer than the one on which they want to use Send/Receive in Paratext 10 Studio can skip to [Step 2](#2-set-up-registration-in-paratext-10-studio).

## 1. Get a Paratext Registry account

> [!TIP]
> Skip this step if you already have Paratext 9 Send/Receive working on any computer.

Follow Paratext 9's [registration instructions](https://paratext.org/registration/), either on the
- [Paratext Registry](https://registry.paratext.org/) or the
- [Paratext Registry (development)](https://registry-dev.paratext.org/)

## 2. Set up Registration in Paratext 10 Studio

> [!TIP]
> Skip this step if you already have Paratext 9 Send/Receive working on the computer on which you want to use Send/Receive in Paratext 10 Studio.

Users must connect their Paratext registration on the computer on which they want to use Send/Receive in Paratext 10 Studio (or in Paratext 9).

The simplest way to set up Paratext Registration information is to use the Paratext Registration Information dialog in Paratext 10 Studio:

1. Open Paratext 10 Studio
2. Click Menu → Help → Paratext Registration Information...
3. Enter your name, registration code, and email address exactly as they appear in the Paratext Registry
4. Optionally, expand the Internet Settings dropdown and adjust the settings as desired.
5. Click Save and Restart

<details><summary>Optional: Set up Paratext Registration Info manually</summary>
<p>

Users can alternatively create registration files on the computer on which they want to use Send/Receive in Paratext 10 Studio using one of the following methods:

### 2a. Create registration files with Paratext 9 

1. Install Paratext 9
2. Enter registration info in Paratext 9
3. If you're running Paratext 10 Studio on the same computer, you're done. 
4. Otherwise, copy these registration files to your Paratext 10 Studio computer for use in Step 3:
    * `%localappdata%/Paratext100/InternetSettings.xml` and 
    * `%localappdata%/Paratext100/RegistrationInfo.xml`

### 2b. Create registration files with a template

Create your own registration files based on these templates.

#### `RegistrationInfo.xml` template:

```xml filename="RegistrationInfo.xml"
<?xml version="1.0" encoding="utf-8"?>
<RegistrationData>
  <Name>YOUR-NAME</Name>
  <Code>YOUR-PARATEXT-REGISTRATION-CODE</Code>
  <Email>YOUR-EMAIL@EXAMPLE.COM</Email>
  <SupporterName />
</RegistrationData>
```

Replace `YOUR-NAME`, `YOUR-PARATEXT-REGISTRATION-CODE`, and `YOUR-EMAIL@EXAMPLE.COM` with your information from the Paratext Registry.
 
#### `InternetSettings.xml` template:

```xml filename="InternetSettings.xml"
<?xml version="1.0" encoding="utf-8"?>
<InternetSettingsMemento>
  <SelectedServer>Development</SelectedServer>
  <PermittedInternetUse>Enabled</PermittedInternetUse>
  <ProxyPort>0</ProxyPort>
</InternetSettingsMemento>
```

Configuration Options:
 - Change the value of `<SelectedServer>` to `Production` if you want to use the production server.
 - For `<PermittedInternetUse>`, choose a value from `Enabled`, `VpnRequired`, `Disabled`, and `ProxyOnly`.

## 3. Place registration files on your computer

If you’re running Paratext 9 with on the same computer as Paratext 10 Studio, you’re done. Paratext 10 Studio knows where to find Paratext 9's registration files.

Otherwise, place the registration files from Step 2 in locations where Paratext 10 Studio expects them.

On Windows
*  `%localappdata%/Paratext100/InternetSettings.xml` and 
* `%localappdata%/Paratext100/RegistrationInfo.xml`

On macOS
* `~/Library/Application Support/Paratext100/InternetSettings.xml` and 
* `~/Library/Application Support/Paratext100/RegistrationInfo.xml`

On Linux
* `~/.local/share/Paratext100/InternetSettings.xml` and 
* `~/.local/share/Paratext100/RegistrationInfo.xml` 

</p>
</details> 


## 3. Install Mercurial 

[Download Mercurial](https://wiki.mercurial-scm.org/Download) and install it.  
Then make sure Paratext 10 Studio can find it.

> [!NOTE]
> Mercurial is the revision control tool used by Send/Receive.  We recommend version 4.8.2, but versions 4.3–5.1 should all work. Versions 5.2 and above will Send/Receive projects with the server but will not be able to show all differences between project updates properly.
> 
> Paratext's Mercurial scripts are written in python 2 and are not fully compatible with python 3. Mercurial version 5.2 and above defaults to python 3. Once Paratext's Mercurial scripts are updated to support python 3, then newer Mercurial versions should work fully.

### Install Mercurial on Windows
Mercurial is installed at an expected location by Paratext 9.  
If you choose not to install Paratext 9, install Mercurial or TortoiseHG directly.

[Download Mercurial 4.8.2 for Windows](https://www.mercurial-scm.org/release/windows/Mercurial-4.8.2-x64.exe) (direct)

### Install Mercurial on Linux
If you are running [Paratext 10 Studio from the snap store](https://snapcraft.io/paratext-10-studio), you do not need to install Mercurial separately. It comes bundled with Paratext. If you are working on Paratext 10 Studio as a software developer, you will need to install Mercurial separately.

On Ubuntu 22, you can install Mercurial 4.8.2 this way:
```
sudo apt install python2-dev python-pip python2
sudo pip2 install mercurial==4.8.2
sudo apt remove python2-dev python-pip
```

On Ubuntu 24, python2 is no longer supported by the default package management servers. You can install the latest version of Mercurial this way:
```
sudo apt-get install mercurial
```

Or read [how to build Mercurial package files](https://wiki.mercurial-scm.org/Download#Linux_.28.deb.29) yourself.

### Install Mercurial on macOS
Install Mercurial or TortoiseHG with the above guide or with Homebrew
* ```
  brew install mercurial                    # Get Mercurial with Homebrew, or
  ```

* ```
  brew install tortoisehg                   # Get TortoiseHG with Homebrew
  xattr -c /Applications/TortoiseHg.app     # Disable quarantine, or
  ```

* [Download TortoiseHg 5.3.2 for macOS](https://www.mercurial-scm.org/release/tortoisehg/macos/TortoiseHg-5.3.2-mac-x64-qt5.dmg) (direct).

On Apple Silicon (M1–4), you may [need to disable Gatekeeper's quarantine](https://github.com/paranext/paranext/wiki/Troubleshooting-Guide#application-issues)—assuming you trust TortoiseHg.

### Help Paratext Studio find Mercurial
Paratext 10 Studio will look for Mercurial at specific paths.

Windows
  * `C:/Program Files/Mercurial/hg.exe` or
  * `C:/Program Files/Paratext 9/Repository/HgResources/Mercurial/hg.exe` or 
  * `C:/Program Files/TortoiseHg/hg.exe`

Linux
* `/usr/bin/hg` or
* `/usr/local/bin/hg` or 
* `/opt/local/bin/hg` or

macOS
* `/Applications/TortoiseHg.app/Contents/MacOS/hg` or
* `/usr/bin/hg` or
* `/opt/local/bin/hg` or

If you install Mercurial in a different location, you may need to 
* create a softlink to an expected location, or
* specify the path in setting "Mercurial Config → Mercurial (hg) Executable Path" (`platform.hgExecutablePath`).