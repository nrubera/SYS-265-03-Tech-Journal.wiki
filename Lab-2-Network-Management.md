For this lab I had to setup a network monitor system on a Linux box on my network. It will be utilizing SNMP services in order to do this, with these services I can query machines on my network for their SNMP properties. The first step for this was to first enable SNMP services on my PfSense firewall, the screenshots below shows the firewall settings:

![image](https://user-images.githubusercontent.com/70775749/107658469-28a6ba00-6c54-11eb-86f7-509d820bd3f3.png)

![image](https://user-images.githubusercontent.com/70775749/107658535-352b1280-6c54-11eb-9c59-0e80b9377765.png)

The screenshot below shows a SNMP query on my firewall through a PowerShell SSH session.

![image](https://user-images.githubusercontent.com/70775749/107658723-6c99bf00-6c54-11eb-9a6e-8c3f2992e391.png)
