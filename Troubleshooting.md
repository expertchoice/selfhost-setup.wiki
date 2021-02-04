What could go wrong?

**Site at the FQDN specified in the setup.ini doesn't load or is not found**

Possible causes:
* You might not have access to the webserver. Try pinging it.
* IIS not installed or not configured properly. From the webserver with IIS on it, browse to http://localhost. If IIS is running, a "hello world" type page will load
* The SelfHostSetup.ps1 script fails to create the site. new sites can be added through the IIS GUI. Click on "Add Website" and fill in the form.

**Webserver cannot access database**
* If the website does load, you may see an error message near the bottom of the page in the middle. Hover your cursor over the error message to see a more detailed explanation of the error in a tooltip.
* Database address or credentials are incorrect.
* Database is not yet created. Go to [this step](https://github.com/expertchoice/selfhost-setup/wiki/Creating-a-database,-workgroups-and-installing-your-license) for instructions on how to create it.

**General**
There are three main configuration files:
* setup.ini - contains most configuration items, and is used by SelfHostSetup.ps1 to update these configuration files:


* appSettings.config (in application folder) - this file is updated by SelfHostSetup.ps1. Check this file when troubleshooting to make sure the values are correct.
* connections.config (in application folder) - - this file is updated by SelfHostSetup.ps1. Check this file when troubleshooting to make sure the values are correct.
 

[Previous](https://github.com/expertchoice/selfhost-setup/wiki/Install-Expert-Choice-Self-host-instance)

[Table of Contents](https://github.com/expertchoice/selfhost-setup/wiki/Selfhost-setup-instructions)