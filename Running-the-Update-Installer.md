# How to build and run the Manual Update Installer

If you just want to download and run the Manual Update Installer, please follow these steps.

Because the Manual Update Installer is distributed only in source code form but not in binary form (.EXE), you need to **build** the tool before you can run it. This is however not as hard as it sounds:

1. You will need to install the following build tools for .NET 4.6. If you have already done this before on your computer (or you have Visual Studio 2015 installed), please skip to step 2.

    1. If you're running an Windows version **older than Windows 10**, download and run the <a href="https://go.microsoft.com/fwlink/?LinkId=528259" target="_blank">.NET Framework 4.6</a> installer. On Windows 10 and higher, the .NET Framework 4.6 is already included.
    1. Download and run the <a href="https://www.microsoft.com/en-us/download/details.aspx?id=48159" target="_blank">Microsoft Build Tools 2015</a> installer.
    1. Download and run the <a href="https://go.microsoft.com/fwlink/?LinkId=528261" target="_blank">.NET Framework 4.6 Targeting Pack</a> installer. When the download page prompts you which file to download, select **NDP46-TargetingPack-KB3045566.exe**.


1. Download the [Manual Update Installer as ZIP file](https://github.com/TTExtensions/ManualWindowsUpdateInstaller/archive/master.zip) and extract it.<br>

1. Open the extracted folder and double-click on the **BUILD** script file.

1. A console window should pop up displaying the build status. Please wait until it shows "Build successful".

1. Now open the folder "WindowsUpdateManualInstaller". There, you will find a folder "bin" with another folder "Release". It should now contain the Manual Update Installer executable read to run (WindowsUpdateManualInstaller.exe)
