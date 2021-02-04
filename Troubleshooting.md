What could go wrong?

* SelfHostSetup.ps1 fails to add site to IIS


* webserver cannot access database


* database address or credentials are incorrect


**General**
There are three main configuration files:
* setup.ini - contains most configuration items
* appSettings.config (in application folder) - this file is updated by SelfHostSetup.ps1. Check this file when troubleshooting to make sure the values are correct.
* connections.config (in application folder) - - this file is updated by SelfHostSetup.ps1. Check this file when troubleshooting to make sure the values are correct.
 

[Previous](https://github.com/expertchoice/selfhost-setup/wiki/Configure-the-Comparion-setup-file)

[Table of Contents](https://github.com/expertchoice/selfhost-setup/wiki/Selfhost-setup-instructions)