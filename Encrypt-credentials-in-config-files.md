To encrypt the login credentials that are contained in the config files, follow this procedure:

1.  Download zip file containing batch files for encryption from here http://chilp.it/ffc4d70
2.  (Optional) Download instructional video from here: http://chilp.it/9f69b99
3.  Extract the zip file.
4.  Go to IIS manager
5.  Right-click the desired site and choose Explore
6.  From the window with the extracted zip file, copy MailSettings.config and web.config into the Application directory
7.  Go up one directory (this directory contains the Application folder)
8.  Copy the four .bat files to the directory in the previous step
9.  To encrypt clear text passwords:
10  Run 1_create_key.bat (as administrator?) to create the key
11. Run 2_import_key.bat (as administrator?) to import the key (import into what?
12. Run 3_encrypt_config.bat to encrypt clear text passwords.
13. Check your connections.config and observe the passwords are now encrypted

* If you need to decrypt, you can run 4_decrypt.bat (or you can delete it if you don't want the capability to decrypt)