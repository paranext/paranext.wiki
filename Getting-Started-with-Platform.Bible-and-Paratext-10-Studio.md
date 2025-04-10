## Installing Platform.Bible or Paratext 10 Studio

> [!WARNING]  
> Platform.Bible and Paratext 10 Studio are not yet recommended for use with active translation projects (except by invitation from the development team). For now, viewing or editing projects in this software may result in **data loss**. 

If you would still like to try them, you can get early release installers:

- [Download **Platform.Bible**](https://github.com/paranext/paranext-core/releases) on GitHub, or
- [Ask for **Paratext 10 Studio**](https://discord.gg/jKPr4Trn73) on Discord. We will update here soon when we have public links that are ready to distribute.

You may need to take a few additional steps [to run this software](https://github.com/paranext/paranext-core/tree/main?tab=readme-ov-file#users) and (for Paratext Studio) [to Send/Receive](https://github.com/paranext/paranext/wiki/How-to-make-Send-Receive-work-in-Paratext-10-Studio).

## Preparing Scripture projects

Choose and prepare a test or training project
* not an active translation
* unzipped
* in a format compatible with Paratext 9
* where the name of its folder is the project's [Short Name](https://paratext.org/ufaqs/how-do-i-change-the-name-of-my-project/)

| Example | Folder and file names               | Short Name | Note                                   |
|---------|-------------------------------------|------------|----------------------------------------|
| Good    | `ICAP-P7T/*.PT7`                    | ICAP-P7T   | Training project with Paratext 7 files |
| Bad     | `ICAP-P7T.zip`                      | ICAP-P7T   | Zipped                                 |
| Good    | `zzIban/*.sfm`                      | zzIban     | Test copy of Iban with SFM files       |
| Bad     | `Iban Test Bible Jan 16 2024/*.sfm` | zzIban     | Name mismatch                          |
| Bad     | `Iban/*.sfm`                        | Iban       | Original project                       |
| Bad     | `bible_nlp/eng/Genesis_1-50.txt`    |            | Can't use `.txt` files                 |



If the project works as-is in Paratext 9, no changes are needed. You can copy a project folder directly from `C:/My Paratext 9 Projects` (Windows only).

If you choose an active Paratext 9 project, you accept a risk of data loss. To reduce your risk, make a backup of your project in Paratext 9, and do not open the backup in Platform.Bible or Paratext 10 Studio.)

## Loading Scripture projects

To load Scripture projects,

1. Place the projects in the **Paratext 9 Projects** folder based on your application and operating system:

  | Product and Operating System      | File Folder Location                                             |
  |-----------------------------------|------------------------------------------------------------------|
  | Platform.Bible for Windows        | `%USERPROFILE%/.platform.bible/projects/Paratext 9 Projects`     |
  | Platform.Bible for Mac and Linux  | `~/.platform.bible/projects/Paratext 9 Projects`                 |
  | Paratext Studio for Windows       | `%USERPROFILE%/.paratext-10-studio/projects/Paratext 9 Projects` |
  | Paratext Studio for Mac and Linux | `~/.paratext-10-studio/projects/Paratext 9 Projects`             |

2. Open Platform.Bible or Paratext 10 Studio
3. To show **Home**,
  * In Platform, click **Platform** on the menubar, then click **Home…**, or
  * In Paratext, click **Paratext** on the menubar, then click **Home…**  <!--, or-->
  <!--* To make a new tab, click **+** in next to a list of tabs.-->
4. Find your project, and click **Open** next to it.

<div style="display: flex; flex-wrap: wrap; gap: 10px;">
        <img src="https://github.com/user-attachments/assets/3475dd83-0a8f-41f7-8290-1ed0f16e165a" alt="Screenshot of Platform with `Platform > Home` menu highlighted" width="450">
        <img src="https://github.com/user-attachments/assets/59d5e9fc-d8ac-4123-ba25-fae0d01e6975" alt="Screenshot of Home" width="450">
</div>

## Troubleshooting Projects and Resources

You will only be able to edit Scripture that you have permissions to edit in Paratext 9.

If you are able to view a project but not edit it, edit the project's `Settings.xml` file and change the `Editable` element from `F` to `T`. Please only do this if you are an admin on the project and understand the implications.