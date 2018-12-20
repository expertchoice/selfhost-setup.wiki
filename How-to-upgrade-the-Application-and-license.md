### Upgrading Comparion

After you've configured your IIS and SQL Server, you need to extract the Comparion Application to your machine hosting IIS.  

To upgrade Comparion, extract the contents of the new zip you received to your **C:\Websites** directory and keep the path name.   So if your zip file is named **5.70.016.45531PS-SH.zip** your **C:\Websites** directory should look like:

>     C:\Websites
>         5.70.016.32132PS-SH
>         5.70.026.33618PS-SH
>         5.70.116.44351PS-SH
>         5.70.216.45531PS-SH

Open up the `setup.ini` file in the directory that is currently installed.  If you open Comparion, you should see the version number in the bottom right corner of the web page.  This will let you know which directory to examine.  Now open up the `setup.ini` in the directory of the latest version you extracted.  Copy all of the values `[setup]` from the old version and paste those over the values in `[setup]` in the new version.  **It is very important you do not overwrite the items in the `[info]` section.**  If you do overwrite these, your system will show the installed version incorrectly.

Save the new `setup.ini` file, and open Powershell as an _Administrator_.  Navigate to the new directory.  Type the following:  

>notepad setup.ini

Verify the information in this setup file is correct, including the the value **INFO_APPVERSION** matches the name of the directory.  If everything looks correct, close this file then type:

> .\SelfHostSetup.ps1

This will unregister the previous installed application and register the new one.  Open the site to verify the correct version appears in the lower corner of the system.  If you are getting a message in the center of the screen in a red color about the database needs updating, login to the system with the **admin** account.  After logging in, navigate to the installation page.  This is done by adding "/install" to the end of your URL.  So if your application resides at http://comparion.example.com, navigate to http://comparion.example.com/install.  You will see one or more checkboxes **that are not grayed out** indicating patches that need to be executed.  Select the first enabled checkbox, then press the **Apply Patches** button at the bottom of the screen.  Repeat this process until there are no more selectable checkboxes.  Click the **Return** button at the bottom right corner of the screen.  You should now be at the application home page and the red message about the database should be gone. 

### Installing a new license

The process for installing a new license is the same as when you [installed your initial license](https://github.com/expertchoice/selfhost-setup/wiki/Creating-a-database,-workgroups-and-installing-your-license#installing-a-new-license-file).  Don't forget to install the new license to all of your existing workgroups, but also your **system workgroup**.

[Table of Contents](https://github.com/expertchoice/selfhost-setup/wiki/Selfhost-setup-instructions)