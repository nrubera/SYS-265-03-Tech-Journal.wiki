For this lab I had to setup and configure a DHCP server for my network. To do this I used Pfsense and the DHCP feature to make my firewall into a DHCP server. I had to login to my firewall and then add the DHCP feature. I then had to setup the IP range I wanted for the network. This is shown in the screenshot below.

![image](https://user-images.githubusercontent.com/70775749/107525042-6dfbb680-6b84-11eb-960b-e93be046ea0b.png)

After changing all of these setting and saving them, I then just had to change the IPv4 networking on my Windows Workstation to automatically obtain addressing information. After that I had to run the following commands to get a new DHCP address:

**ipconfig /release**

**ipconfig /renew**

These commands lead to the following when running ipconfig:

![image](https://user-images.githubusercontent.com/70775749/107525304-b74c0600-6b84-11eb-92b3-bbbed942a8ec.png)