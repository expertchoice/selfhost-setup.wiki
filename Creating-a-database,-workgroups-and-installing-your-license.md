Comparion Self Host Setup Instructions - Set up Comparion for Use
1.	Open up a browser and browse to the URL you specified for your Comparion installation in the previous step, “Configure the Comparion setup file”.
2.	In the URL, remove anything after the single forward slash / with the word install<br>
a.	For example, Subdomain.PrimaryDomain.TopLevelDomain/install
3.	Press Enter; the Install Databases page will display
4.	Click the Create Database(s) button; it will take a few seconds to create the databases
5.	After the databases are created, click the Comparion logo at upper left<br>
a.	Ignore the “license key not found” error<br>
b.	Login as admin using the default password admin<br>
&nbsp;&nbsp;&nbsp;&nbsp; i.	Instructions for changing the default admin password are below
6.	Select the System Workgroup to open the fold and choose License
7.	Click the Edit Workgroup button
8.	Click the Choose File button and browse to where you saved your license file and select it
9.	Enter the license key that was given to you
10.	Click OK; setup of the system workgroup is now complete<br>
a.	The system workgroup is required, but you’ll not re-visit it again
11.	From the System Manager drop-down at upper right, Manage System, Workgroups<br>
a.	If the New Workgroup button is disabled (dimmed), log out then log back in again and repeat this step
12.	Click the New Workgroup button
13.	Enter a title for your workgroup
14.	Enter the workgroup manager<br>
a.	Enter email address first, then name<br>
b.	For example: joe@mycompany.com Joe Smith<br>
c.	If you get a JSON error, you can ignore it (Click OK)
15.	Click the Choose File button and browse to you saved your license file and select it
16.	Enter the license key that was given to you
17.	From the Workgroup drop-down to the right of the logo at upper left, select the workgroup you just added. Do not remain in the System Workgroup.<br>
a.	Accept the EULA
18.	From the System Manager drop-down at upper right, select Manage Workgroup, Manage Participants
19.	Click the key icon in the same row as your workgroup manager to set or reset the workgroup manager password.<br>
a.	You can choose to Generate a Random Password, which will be emailed to the Workgroup Manager’s email address. (Assuming you successfully set up your email server in an earlier step); or<br>
b.	You can choose to manually set a password.
20.	Comparion is now set up for use. The workgroup manager can log in and add additional participants, models, etc.

To change the admin password, while logged in as admin, from the System Manager drop-down at upper right, choose Personal Settings and specify a new password or click the Generate link to have one generated for you. Make sure you save the new admin password somewhere you’ll be able to find it if needed.

**Next:** [How to upgrade the Application and license](https://github.com/expertchoice/selfhost-setup/wiki/How-to-upgrade-the-Application-and-license)

[Table of Contents](https://github.com/expertchoice/selfhost-setup/wiki/Selfhost-setup-instructions)