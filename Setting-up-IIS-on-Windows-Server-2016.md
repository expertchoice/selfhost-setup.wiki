Use Server Manager to add roles and features to enable IIS and the necessary components.  (On Windows 10, use _Control Panel | Turn Windows features on or off_ instead of Server Manager and define only the features.) From a fresh Windows Server 2016 you will need to run through the process twice, as some of the features are not available until the required components have been installed.  Whenever the wizard prompts you to install required features, accept the default.  First select **Web Server (IIS)** and then marked roles as shown below:

![Adding Roles (first time)](https://github.com/expertchoice/selfhost-setup/blob/master/Roles%201.png)

After the installation finishes, then add the following roles and features:

![Adding Roles (second time)](https://github.com/expertchoice/selfhost-setup/blob/master/Roles%202.png)

**Next:** Acquire your server's certificate [encoded value and thumbprint](https://github.com/expertchoice/selfhost-setup/wiki/Machine-Certificates)

[Table of Contents](https://github.com/expertchoice/selfhost-setup/wiki/Selfhost-setup-instructions)