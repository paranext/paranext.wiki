## Installing Platform.Bible or Paratext 10 Studio

> [!WARNING]  
> Platform.Bible and Paratext 10 Studio are not yet recommended for use with active translation projects (except by invitation from the development team). For now, viewing or editing projects in this software may result in **data loss**. 

If you would still like to try them, you can get early release installers:

- [Download **Platform**](https://github.com/paranext/paranext-core/releases) on GitHub, or
- [Ask for **Paratext 10 Studio**](https://discord.gg/jKPr4Trn73) on Discord. We will update here soon when we have public links that are ready to distribute.

You may need to take a few additional steps [to run this software](https://github.com/paranext/paranext-core/tree/main?tab=readme-ov-file#users) and (for Paratext Studio) [to Send/Receive](https://github.com/paranext/paranext/wiki/How-to-make-Send-Receive-work-in-Paratext-10-Studio).

## Loading Scripture projects

To load Scripture projects from Paratext 9, perform the following steps:

1. Ideally, use a test or training project. If you choose to accept the risk of data loss by using an active Paratext 9 project, first make a backup of your project in Paratext 9. Do not open the backup from Paratext 9 in Platform.Bible or Paratext 10 Studio.
2. Make sure the projects are in unzipped Paratext 9-compatible format. If the projects work in Paratext 9 (e.g. you are copying your projects from `C:/My Paratext 9 Projects`), no action is necessary.
3. Place the projects in the appropriate projects folder based on your application and Operating System:
  - Platform.Bible
    - Windows: `%USERPROFILE%/.platform.bible/projects/Paratext 9 Projects`
    - Mac and Linux: `~/.platform.bible/projects/Paratext 9 Projects`
  - Paratext 10 Studio
    - Windows: `%USERPROFILE%/.paratext-10-studio/projects/Paratext 9 Projects`
    - Mac and Linux: `~/.paratext-10-studio/projects/Paratext 9 Projects`

Now, you can open Platform.Bible or Paratext 10 Studio, click the menu button in the top left corner, click "Open Scripture Editor", choose your project, and open it!

![image](https://github.com/user-attachments/assets/69794f83-cd7c-4338-a3d4-dfc59a097c4e)

- Note: If you do not see your project in the dialog that appears when you click "Open Scripture Editor", try clicking "Open Resource Viewer" instead and see if it appears there. If so, and you want to edit this project, you need to edit the project's `Settings.xml` file and change the `Editable` element from `F` to `T`. Please only do this if you are an admin on the project and understand the implications.
- Note: You will only be able to edit Scripture that you have permissions to edit in Paratext 9.
- Note: Zipped resources are not supported at this time.