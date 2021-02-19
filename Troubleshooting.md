What could go wrong?

**Site at the FQDN specified in the setup.ini doesn't load or is not found**

* You might not have access to the webserver. Try pinging it.
* IIS not installed or not configured properly. From the webserver with IIS on it, browse to http://localhost. If IIS is running, a "hello world" type page will load
* The SelfHostSetup.ps1 script fails to create the site. Run IIS manager and attempt to verify the existence of the site. If the site does not exist, new sites can be added through the IIS GUI. Click on "Add Website" and fill in the form.
* After changing some configuration values the website needs to be restarted from IIS Manager.

**Webserver cannot access database**
* If the website does load, you may see an error message near the bottom of the page in the middle. Hover your mouse over the error message to see a more detailed explanation of the error.
* Database address or credentials are incorrect.
* Database is not yet created. Go to [this step](https://github.com/expertchoice/selfhost-setup/wiki/Creating-a-database,-workgroups-and-installing-your-license) for instructions on how to create it.

**Resources not loaded**
* Make sure IUSR_* permissions include the /DocMedia folder
* Make sure the DocMedia folder is not empty 

**About Setup and Config Files**
* setup.ini - contains configuration items, and is used by SelfHostSetup.ps1 to update the configuration files located in the Application folder.
* appSettings.config - Check this file when troubleshooting to make sure the values are correct.
* connections.config - Check this file when troubleshooting to make sure the values are correct.

[Installation](https://github.com/expertchoice/selfhost-setup/wiki/Install-Expert-Choice-Self-host-instance)

[Table of Contents](https://github.com/expertchoice/selfhost-setup/wiki/Table-of-contents-for-Expert-Choice-self-host-setup)