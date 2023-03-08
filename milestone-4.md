**day 1**

**Install adcs and root CA**
* Install-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools
* Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CryptoProviderName "ECDSA_P256#Microsoft Software Key Storage Provider" -KeyLength 256 -HashAlgorithmName SHA256

![image](https://user-images.githubusercontent.com/58434225/223767543-f505238c-f951-4dcd-be62-9dd57ae2cb36.png)


