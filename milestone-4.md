**day 1**

**Install adcs and root CA**
* Install-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools
* Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CryptoProviderName "ECDSA_P256#Microsoft Software Key Storage Provider" -KeyLength 256 -HashAlgorithmName SHA256

![image](https://user-images.githubusercontent.com/58434225/223767543-f505238c-f951-4dcd-be62-9dd57ae2cb36.png)

**change time zone**
![image](https://user-images.githubusercontent.com/58434225/227329473-e2d780ab-33a7-4c50-a949-d0789b8c10a4.png)
* implement these commands on dc1
* w32tm /config /syncfromflags:manual /manualpeerlist:[pool.ntp.org](http://pool.ntp.org/)
* net stop w32time
* net start w32time
* w32tm /resync
* w32tm /query /source

![image](https://user-images.githubusercontent.com/58434225/223770033-95f752f9-a416-4d9b-bbdf-ccf60c162b59.png)
![image](https://user-images.githubusercontent.com/58434225/223770469-48536118-a118-49e7-b2e4-18e7aadcb1ed.png)
![image](https://user-images.githubusercontent.com/58434225/227332359-642b3ca6-84c8-42fc-86f6-0d529e525da2.png)

**create ad cs account**
![image](https://user-images.githubusercontent.com/58434225/227656948-8c7e3a58-88da-48f6-b4de-549268665e97.png)








