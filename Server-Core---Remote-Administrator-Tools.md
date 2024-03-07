# Server Core / Remote Administrator Tools

### Disclaimer: These are instructions taken from the course SYS-255 from Champlain College.

Note: This lab is the first lab in the second half of our course. From this point, it’s time to level up, and as such we will be providing fewer detailed steps going forward. This will require you to use your existing experience and to research items on your own, preparing you for industry. You got this! :)
 
### Objectives:
Setup a Windows 2019 Server Core machine to act as a file server.  Use the command line to perform usual local tasks (change the IP, change the server name, etc).  
Connect to the new server FS01 from AD02 using RSAT and add File Services.

### Prerequisites
Week 06 Assessment  (we will build off the existing assessment lab framework for most of the remainder of the term).

### FS01 Requirements
* hostname = FS01-firstname
* Domain = yourdomain.local
* IP = 10.0.5.8
* Gateway & DNS IP’s
* Join the server to your AD domain, after new OS is configured as previous OS’s
* Connect to new server from ad02 using RSAT and add the File Services Role
* Create a security group

### Instructions
You can either click [here](https://docs.google.com/document/d/1KpYwF1PRyMXiH41lmYAh_2wodR8tMX15X0OttldTJdc/edit?usp=sharing)
or, click this long link for the lab instructions: https://docs.google.com/document/d/1KpYwF1PRyMXiH41lmYAh_2wodR8tMX15X0OttldTJdc/edit?usp=sharing

### Notes
The only two issues that I ran into were struggling to change the ip address for fs01, and finding permission section for the sales folder.
The fix for the IP address was in section 8 in s config. I just needed to play around with the settings until it switched the IP. That was roughly a 5 minute fix and did not take very long.

Steps in order to navigate to the permissions in the sales folder you created. 

1. Go to the File and Storage Services in DNS (Its at the bottom of the List)
2. Click on Shares
3. Click on the arrow on fs01-seb to show the sales folder
4. Right Click on the folder and go to properties
5. Go to the permissions sections (right below general)
6. Click on customize permissions
7. Lastly go from the permissions tab to the share tab to change your permissions!

Besides these two errors I had, as long as you follow the steps, and you understand all the content from the previous labs you honestly should not struggle to much with this lab.


