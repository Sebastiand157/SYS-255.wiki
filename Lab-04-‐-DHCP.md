# Lab 04 - DHCP

### Disclaimer: These are instructions taken from the course SYS-255 from Champlain College.

Have you ever had to manually configure an IP address when connecting to a wifi or cellular network?  Of course not! Behind the scenes, DHCP has been taking care of you. This lab will illustrate how DHCP works and why it is a core service in any network with clients.

### Objectives
Install and configure Linux DHCP service on dhcp01.seb.local

### Prerequisites:
Lab 3
Lab 2
Lab 1

### Putty

Use either PuTTY (which you download + install) or Powershell SSH from AD01 to access your CentOS server from now on!  This allows you to copy/paste from your Windows system (you can login into Canvas from here).  You can open up multiple windows should you wish.  

Note: Powershell SSH is somewhat newer, and you may experience occasional keyboard issues.  If this is the case, move to PuTTY.  In order to pull down PuTTY from the internet, you will want to disable IE Enhanced Security Configuration on Server Manager. (This can be found on AD)

### Results
Again overall this lab was extremely straightforward as long as you follow the steps. The only issue I had was forgetting to switch the server from WAN to LAN. Once I had fixed that everything was working completely fine.

### Research
Wireshark can capture various things that happen with DHCP, Here are a list of things that it can capture that you can view: DHCP Discover, DHCP offer, DHCP Request, DHCP Acknowledge, DHCP Lease Renewal.

### Instructions
Click [here](https://docs.google.com/document/d/1POxySySDQSqfDrfRn2q8oP0Jy3BYkdPmIzVMslFrWdc/edit?usp=sharing) to view the instructions







