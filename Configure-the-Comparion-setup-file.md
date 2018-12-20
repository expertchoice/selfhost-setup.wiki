1. Replace the instances `comparion.example.com` of your FQDN, eg. `comparion.acme.org` in the `setup.ini`file.
2. Set the `DB_COMPARION` value to the name you wish to call your Comparion database.
3. Leave `OPTIONS_ForceSSL` set to 0 until you get the system running.  Afterwards you can change this value to 1, run the `SelfHostSetup.ps1` script again and then manually install your SSL certificate for this site.  This will force all http requests to be redirected to https.
4. Comparion requires access to an SMTP server to send emails to users.  Enter the values for the `SMTP_` sections accordingly.  You may have to experiment with changing `SMTP_UseSSL` from 1 to 0 depending upon your SMTP server.
5. Enter the correct values for the `SqlServer` entries.  If you are specifying that you are using a "Trusted" connection, make sure you don't have values for the SQL Server username and password.  The account you specify, regardless of the connection type needs to have at least db creation and owner privileges in order to create and modify the datbase.  If you are using Trusted connection, you need to make sure the account that is running under the websites Application Identity in IIS is able to authenticate against the SQL Server.
6.  Please see the document `Getting encoded value and thumbprint frrom a machine certificate` to see how to get the values for `WCERT_encodedvalue` and `WCERT_THUMBPRINT`.

>     [setup]
>     DNS_FQDN=comparion.example.com
>     DNS_EVALSITE=r-comparion.example.com
>     DB_COMPARION=ComparionDB  
>     OPTIONS_ForceSSL=0
>     SMTP_FullEmail=admin@example.com
>     SMTP_Name=SelfhostAdministrator 
>     SMTP_Password=SMTP_PASSWORD 
>     SMTP_Port=25  
>     SMTP_Server=smtp.example.com
>     SMTP_User=donotreply@example.com
>     SMTP_UseSSL=1
>     SqlServerAddress=localhost
>     SqlServerTrusted=false
>     SqlServerUser=
>     SqlServerPassword=
>     WCERT_encodedvalue=
>     WCERT_THUMBPRINT=
>     FogBugz_AutoSubmit=0
>     FOGBUGZ_Area=
>     FOGBUGZ_Email=
>     FOGBUGZ_Feedback=
>     FOGBUGZ_Project=
>     FOGBUGZ_Submit=
>     FOGBUGZ_AutoSubmit=0
>     FOGBUGZ_User=
>     OPTIONS_HttpErrors=DetailedLocalOnly
>     OPTIONS_DisableAutoCompleteForLogin=0
>     OPTIONS_HideMasterHeader=false
>     OPTIONS_LockTimeout=1
>     OPTIONS_CustomFileRoot=..\
>     [info]
>     INFO_APPVERSION=5.70.015.34084
>     INFO_Changeset=c4d7b730434a
>     [sign]
>     CERTFILE=
>     CERTPASSWORD=
>     PUBLISHER=Expert Choice, Inc.
>     [dnsimple]
>     AccountId=
>     Token=
>     [Azure]
>     EnviornmentName=
>     AzureBaseAddress=
>     ResourceGroupLocation=
>     ResourceGroupName=
>     SubscriptionID=
>     ServicePrincipalAppID=
>     ServicePrincipalKey=
>     TenantID=
>     StorageAccountName=
>     DatabaseEdition=
>     DatabaseServiceLevel=
>     SqlServerName=
>     ServerIP=
>     WCERT_CERTFILE=
>     WCERT_CERTPASSWORD=
>     CTier=
>     CNumberOfWorkers=
>     CServicePlanSize=
>     RTier=
>     RNumberOfWorkers=
>     RServicePlanSize=

To install Comparion, make sure you save `setup.ini`, and then open a Powershell prompt with elevated Administrator privileges.  Navigate to the install directory where `SelfHostSetup.ps1` is located.  Make sure your system can run powershell signed scripts, but executing `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`.  Execute `./SelfHostSetup.ps1'.  Ignore any errors or warnings.  After it is finished, browse to http://FQDN that you specified in step 1.  It may take a while for the system to initialize and detect no datbase is found.  This is normal.  If you make a mistake in setting a value in `setup.ini`, simple fix it, save and run the powershell script again.

When receiving an update, you can simply unzip the package you received next to your current version.  Manually copy over the values you entered from your existing `setup.ini` file to the new one.  Or use a program like WinMerge which allows you to see the differences and copy them over.  Make sure you don't overwrite either of the `INFO_` settings, as that will display the wrong software version.

**Next:** [Setup Comparion for usage](https://github.com/expertchoice/selfhost-setup/wiki/Creating-a-database,-workgroups-and-installing-your-license)

[Table of Contents](https://github.com/expertchoice/selfhost-setup/wiki/Selfhost-setup-instructions)