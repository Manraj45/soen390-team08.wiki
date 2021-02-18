# Instructions
1. Download MySQL [here](https://dev.mysql.com/downloads/installer/)

2. Open the Installer and select the Developer Default
> In theory Server Only should be enough, but Developer Default will give you access to MySQL Workbench

3. In the "Check Requirements" step, press "Execute". It will open up multiple new windows prompting you to install various requirements. Install of them, then click"Next".

4. In the "Installation" step, press "Execute". Once everything has been downloaded, press "Next".

5. Keep pressing "Next" until you are at the "Accounts and Roles" step.

> For the sake of this documentation, the chosen password will be: `1234`. You should choose something more secure.
6. Choose a MySQL Root Password, then press "Next". `You MUST remember this password.`
> Do not create a user account at this step. We will create one through the command line.

7. Keep pressing "Next"/"Execute"/"Finish" until you reach the "Connect To Server" step.

8. Enter the root password you chose (`1234`in our case). Press "Check" to see if the connection is sucessful. Keep pressing "Next"/"Continue"/"Finish" until you exit the setup wizard.

# Creating a database
1. Open Workbench or MySQL terminal

2. Create new database called `bike_erp`