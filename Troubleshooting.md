What could go wrong?

**Site at the FQDN specified in the setup.ini doesn't load or is not found**

Possible causes:
* You might not have access to the webserver. Try pinging it.
* IIS not installed or not configured properly. From the server with IIS on it, browse to http://localhost. If IIS is running, a "hello world" type page
will load
*


**SelfHostSetup.ps1 fails to add site to IIS**
* new sites can be added through the IIS GUI. Click on "Add Website" and fill in the form.

**Webserver cannot access database**


**database address or credentials are incorrect**


**General**
There are three main configuration files:
* setup.ini - contains most configuration items, and is used by SelfHostSetup.ps1 to update these configuration files:


* appSettings.config (in application folder) - this file is updated by SelfHostSetup.ps1. Check this file when troubleshooting to make sure the values are correct.
* connections.config (in application folder) - - this file is updated by SelfHostSetup.ps1. Check this file when troubleshooting to make sure the values are correct.
 

[Previous](https://github.com/expertchoice/selfhost-setup/wiki/Configure-the-Comparion-setup-file)

[Table of Contents](https://github.com/expertchoice/selfhost-setup/wiki/Selfhost-setup-instructions)