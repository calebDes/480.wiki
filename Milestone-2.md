**Day 1**
**getting DC1 installation**
(I lost all of my screenshots of day one because I accidentally closed the tab losing my screenshots I took some of your video instead)
* pull the windows server file from Devins 192.168.3.120:8000
* create a new VM and customize the settings
![image](https://user-images.githubusercontent.com/58434225/217408823-bab71946-373c-4fe8-b067-3fda55a85873.png)
* Set drive as the iso from Devin's page, change the hard drive to thin
* upon boot choose desktop experience 
* go into powershell and input _sconfig_
* change update settings to manual
* set date and time
* apply all updates and wait 

**Day 2**
* update of windows completed
* went to guest os > then clicked install vmware tools
* run setup
![image](https://user-images.githubusercontent.com/58434225/217383561-d2243fa1-9405-4814-914d-a76701eda14f.png)
* get windows-prep file and configure it and run it
![image](https://user-images.githubusercontent.com/58434225/217385217-25779441-d6ba-4805-bc4d-63019775eddf.png)
![image](https://user-images.githubusercontent.com/58434225/217388967-94079155-8e28-43f6-83a6-33949aeefdbd.png)
* reboot box then copy this line and paste it into the powershell
![image](https://user-images.githubusercontent.com/58434225/217407447-b3cfc2ae-270f-4bfd-ad35-af7c0702c659.png)
* this should restart your box after you should go back into the settings of the VM and change the drive from the iso to the host device
* take a snap shot of the VM
* configure IP
![image](https://user-images.githubusercontent.com/58434225/217411693-8f07926e-c0b9-4c80-bfdd-0d6c5e81d270.png)
* change adapter to 480 wan
![image](https://user-images.githubusercontent.com/58434225/217414121-0bfdddde-a383-40a6-9fb5-22fbddbe553c.png)
* sconfig choose 2 and change name to dc1

**active directory/DNS**
* Add-WindowsFeature AD-Domain-Services -IncludeManagementTools
* Install-ADDSForest -DomainName vdom.local -InstallDNS
* Get-Command -Module ADDSDeployment
* Install-ADDSForest -DomainName caleb.local
* Get-ADDomain
* restart 
* get-ADComputer | Format-Table DNSHostName, Enabled, Name, SamAccountName
* Get-WindowsFeature | where {($_.name -like “DNS”)}
* Add-DnsServerPrimaryZone -NetworkId "10.0.17.0/24" -ReplicationScope "Domain"
* Add-DnsServerForwarder -IPAddress 8.8.8.8 -Passthru
* Remove-DnsServer ResourceRecord -Name vcenter.caleb.local -ZoneName "caleb.local" -rrtype A -Force
* Add-DnsServerResourceRecordA -Name "mgmt1" -ZoneName "caleb.local" -AllowUpdateAny -IPv4Address "10.0.17.100" -CreatePtr
* Add-DnsServerResourceRecordA -Name "dc1" -ZoneName "caleb.local" -AllowUpdateAny -IPv4Address "10.0.17.4"
* Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "caleb.local" -AllowUpdateAny -IPv4Address "10.0.17.2" -CreatePtr
* Add-DnsServerResourceRecordA -Name "vcenter.caleb.local" -ZoneName "caleb.local" -AllowUpdateAny -IPv4Address "10.0.17.3" -CreatePtr
* Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
* Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
* Install-WindowsFeature DHCP –IncludeManagementTools
* netsh dhcp add securitygroups
* Restart-service dhcpserver
* Add-DHCPServerv4Scope -Name "Employee Scope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
* Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain caleb.local -DnsServer 10.0.17.4 -Router 10.0.17.2
* Get-DhcpServerv4Scope

**Domain admin**

![image](https://user-images.githubusercontent.com/58434225/219082310-adce7509-3e5b-4b68-af3a-6dee3df85eae.png)

* Apply new dns to other networks

![image](https://user-images.githubusercontent.com/58434225/222194214-ff671d32-b412-4955-b4a9-c07c7015f518.png)

* had to do this to ping domain caleb.local

![image](https://user-images.githubusercontent.com/58434225/226916163-2670b934-be6c-4dfd-a3c6-2b1e2828c360.png)











