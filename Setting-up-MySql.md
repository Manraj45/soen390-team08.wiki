# Instructions
1 - Download MySQL [Here](https://dev.mysql.com/downloads/installer/)

2 - Open the Installer and choose Developer Default (In theory Server Only should be enough, but Developer Default will give you access to MySQL Workbench if you want to use it)

3 - In the "Check Requirements" step, press "Execute". It will open up multiple new windows. Just install everything.

4 - Press "Next".

5 - In the "Installation" step, press "Execute". Once everything is finished downloading, press "Next".

6 - Keep pressing "Next" until you are at the "Accounts and Roles" step.

7 - Choose a MySQL Root Password. You MUST remember this password. For the sake of this tutorial, I will choose 1234, but you should choose something else.

8 - Press "Next" (don't need to create a user account here, we will create it through the command line).

9 - Keep pressing "Next"/"Execute"/"Finish" until the "Connect To Server" step.

10 - Enter your root password you chose, i.e. 1234 in my case. Press "Check" to see if the connection is sucessful. Keep pressing "Next"/"Continue"/"Finish", and you should be finished.

# Creating a database
1 - Open Workbench or MySQL terminal

2 - create new database called `bike_erp`