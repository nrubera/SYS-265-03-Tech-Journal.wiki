For this lab I had to route and reconfigure my network from scratch. After setting up both my firewall and domain controller networking, I installed AD Domain Services on my controller through PowerShell.

Listed below are all of the commands I ran in order to get these modules on my domain controller through the command line rather than a GUI:

**Install-WindowsFeature AD-Domain-Services -IncludeManagementTools**

**Rename-Computer dc1**

**Restart-Computer -Force**

**Install-ADDSForest -DomainName hermione.local -InstallDNS**

![image](https://user-images.githubusercontent.com/70775749/106908360-3d6fd480-66cd-11eb-8984-07d88517a6f9.png)

After installing both the Domain Services and Tree features I created my own domain.

![image](https://user-images.githubusercontent.com/70775749/106909502-5cbb3180-66ce-11eb-9009-41ae71d4336d.png)

After I set up all of my DNS zones and added all computers to the domain, everything appears when I query for computers on the domain.

![image](https://user-images.githubusercontent.com/70775749/106932862-3f925d00-66e6-11eb-939f-6cda069ea792.png)

Also, all of my DNS records are working properly as shown by this command.

![image](https://user-images.githubusercontent.com/70775749/106933288-be879580-66e6-11eb-8d49-fd8d04807dd0.png)




