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

**got help up here**
![image](https://user-images.githubusercontent.com/58434225/228590218-c71a7692-8390-494a-9c2b-f82cf76def93.png)

**add identity source**
![image](https://user-images.githubusercontent.com/58434225/230105340-c0e9df27-da29-449b-909b-43b0dd879271.png)

added vcenter-admins to administrator groups

**Powershell, PowerCLI, and clone**
* sudo snap install powershell --classic
* pwsh
* Write-Host $PSVersionTable
* Install-Module VMware.PowerCLI -Scope CurrentUser
* Get-Module VMware.PowerCLI -ListAvailable
* Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
* Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false

**(because I couldn't get a cert through open ssl I had to uses the vshere account for this step)**

![image](https://user-images.githubusercontent.com/58434225/228590784-770b696f-ed2e-430f-ad63-d73b521fd7af.png)
![image](https://user-images.githubusercontent.com/58434225/228590921-e27a04f2-854e-4f41-9778-f95500b59ee8.png)
![image](https://user-images.githubusercontent.com/58434225/228590996-4921260a-75ee-46f6-95f3-a81d2fd39809.png)

**create new folders**

![image](https://user-images.githubusercontent.com/58434225/229404001-b709484e-f727-48f2-9bb1-645c55ed1d46.png)

**pulled iso**

![image](https://user-images.githubusercontent.com/58434225/229654921-e02e283a-1f35-4d20-a8a7-7fbad01f6377.png)

**created new vm**

![image](https://user-images.githubusercontent.com/58434225/229656512-5a0f80b2-8bc9-4b51-a7a2-8ff88e366887.png)

**added base vm**

![image](https://user-images.githubusercontent.com/58434225/229657037-0c898c3b-4d1b-4d9d-9a20-d6b3181c565b.png)

**PWSH**
![image](https://user-images.githubusercontent.com/58434225/229659618-302470af-5c50-47ea-a36f-23c58b2e9e98.png)
![image](https://user-images.githubusercontent.com/58434225/229659706-293efda1-df8a-40fd-bb0e-d05aa8cdfb7a.png)
![image](https://user-images.githubusercontent.com/58434225/229659794-66dd0195-daac-4efb-b875-5c3e3ee0f735.png)
![image](https://user-images.githubusercontent.com/58434225/229659866-59a3a76f-2705-407d-a49a-f24fa7a8ac02.png)