# Lab 03 - Linux Configuration

### Disclaimer: These are instructions taken from the course SYS-255 from Champlain College.

It is very rare that you will find an enterprise that is either fully Windows, Mac or Linux. You will likely find a heterogeneous environment where many different operating systems are leveraged to accomplish the organization's mission.  In this lab, you will configure an operating system called CentOS.  This particular operating system is open source and has been pre-built for you.  Your job will be to complete the configuration steps to make it useful and manageable in your growing enterprise.

### Prerequisites Lab-02

### Resources
* If you click [here](https://drive.google.com/file/d/159rkSPeDkNa1tEDCzLfifZNbSoiXVGUq/view) it will take you to a video that can help setup DHCP. 

### dhcp01 network settings:
1. IP Address and Netmask - 10.0.5.3/24
1. Gateway - 10.0.5.2
1. DNS - 10.0.5.5
1. Search Domain - seb.local
1. Hostname - dhcp01-seb
(The video above will help setup all of the above)

### Adding a privileged user
Figure out how to add a named user who is a member of the wheel group (Linux’s local admin group on Centos).  Hint: The linked video above also shows how to do this.

### DNS
Take a look at last week's lab, and figure out how to add A and PTR records for dhcp01 to the DNS configuration on ad01.  Test this by issuing a ping from wks01 to dhcp01 using the undistinguished hostname.

### Notes
As long as you watch the video in order to setup the network settings you are good to go. Adding the PTR and A records were simple, and if you forget how to do it then Lab 02 teaches you.