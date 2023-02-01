**enable ssh**
*  via ESXI host client in the actions tab
**Create new Directory**
![image](https://user-images.githubusercontent.com/58434225/214589584-42dea2f0-bbf0-42de-ab1f-f4fbb147bebd.png)
View directory via ssh
![image](https://user-images.githubusercontent.com/58434225/214590838-a6fe2e8a-2d39-4489-b211-c7463b9d1953.png)
wget vyos iso link (http://192.168.3.120:8000/vyos-1.4-rolling-202301111512-amd64.iso)
![image](https://user-images.githubusercontent.com/58434225/214596078-71cfd784-7993-441b-a1b2-4936206607f9.png)
wget ubuntu iso link (http://192.168.3.120:8000/xubuntu-22.04.1-desktop-amd64.iso)
![image](https://user-images.githubusercontent.com/58434225/214597003-212dd22a-bbf0-40c7-90b6-2033e0e351e2.png)
add new virtual switch
![image](https://user-images.githubusercontent.com/58434225/214598318-bb21721b-4260-44ee-81f3-c9a239ae81df.png)
add port group to new switch
![image](https://user-images.githubusercontent.com/58434225/214599100-f1e2f465-f713-4747-bccd-32c253697e10.png)
create a virtual machine
![image](https://user-images.githubusercontent.com/58434225/214601964-30681e9b-b245-4f79-bbc0-cdb54c31a38e.png)
![image](https://user-images.githubusercontent.com/58434225/214602418-821abab2-541a-4990-bb8e-e2a33d005b24.png)
![image](https://user-images.githubusercontent.com/58434225/214602604-eac83dfc-2c32-40cc-a7f4-8aff5eb226a7.png)
![image](https://user-images.githubusercontent.com/58434225/214603499-2a47dc8e-20f9-44fa-86be-56fa706997fd.png)
![image](https://user-images.githubusercontent.com/58434225/214603622-ca0c3c13-b95b-4949-9a62-b75f2e8f3afd.png)
in CD/DVD drive 1 change to data ISO store and use the vyos ISO  
![image](https://user-images.githubusercontent.com/58434225/214603933-8a74b61b-3637-48e9-ba21-b5285866e9ea.png)
![image](https://user-images.githubusercontent.com/58434225/214604592-c5b7df3f-002e-45aa-ae84-eb47de8aa615.png)
access virtual machine and install image
![image](https://user-images.githubusercontent.com/58434225/214605725-b098e838-76b4-4951-ac38-c2f145649c9c.png)
![image](https://user-images.githubusercontent.com/58434225/214606347-8def9a70-1939-473d-9fcc-364ef06826f8.png)
**Configure vyos**
![image](https://user-images.githubusercontent.com/58434225/214609002-985de367-e09d-424c-a012-4a8822a3b196.png)
![image](https://user-images.githubusercontent.com/58434225/214610151-a9ea5286-ede3-4c1d-9b95-9de91e143b4b.png)
![image](https://user-images.githubusercontent.com/58434225/214611162-492e2c08-f10e-4253-98f8-397e5b9af541.png)
**Take Base snapshot**
**update network adapter**
![image](https://user-images.githubusercontent.com/58434225/214613567-4c80e9f4-e7da-4115-b4f6-0e2a3afc807f.png)
![image](https://user-images.githubusercontent.com/58434225/214615456-c381056e-ec41-4b72-8903-56e16dc9643c.png)
**ping 192.168.7.250**
![image](https://user-images.githubusercontent.com/58434225/214615717-8ececfc7-97cd-4356-bf18-ab8208abc604.png)
![image](https://user-images.githubusercontent.com/58434225/214618009-13fcfeb3-b265-431c-a508-e0106d708b4b.png)
![image](https://user-images.githubusercontent.com/58434225/214619287-eeb14cd9-6a7d-47ea-a98b-fca00d6233b9.png)
![image](https://user-images.githubusercontent.com/58434225/214619472-5fc9cfba-79d2-43a3-8b6c-6d9fc7f7d35c.png)
**DNS works and can ping out to the internet**
![image](https://user-images.githubusercontent.com/58434225/214619768-49dca971-7834-4396-b7ab-966a21e7e760.png)
**my interfaces on vyos**
![image](https://user-images.githubusercontent.com/58434225/214619948-7a2de895-57b0-4a4c-bc43-98d2cfa20cfc.png)
**Xubuntu and proof**
* create virtual machine
![image](https://user-images.githubusercontent.com/58434225/215904577-da7ab020-a9bd-4f53-878d-11d78c45eff8.png)
![image](https://user-images.githubusercontent.com/58434225/215904861-7320969b-240c-4680-a2ca-c7defebbe691.png)
![image](https://user-images.githubusercontent.com/58434225/215904959-d431fd21-0037-4e6e-b421-8274e4acae0c.png)
![image](https://user-images.githubusercontent.com/58434225/215905135-4b928e48-2bb7-40fa-ac93-d04509979510.png)
![image](https://user-images.githubusercontent.com/58434225/215905340-7e8b60d0-c1c7-4a16-ba6b-a1c50e7def9b.png)
![image](https://user-images.githubusercontent.com/58434225/215905632-58932ea8-bddc-44f7-9ea0-0cc4dcfc6ca6.png)
**ubuntu start up**
![image](https://user-images.githubusercontent.com/58434225/215906345-083cdbce-580e-4f3c-9aea-ce7e55e3f848.png)
![image](https://user-images.githubusercontent.com/58434225/215909617-e9b45818-399f-4316-b4d7-593ff732beb1.png)
![image](https://user-images.githubusercontent.com/58434225/215910079-e9c9df0c-ff59-443a-9bfd-83b617e33400.png)
**after set up switch back to host drive**
![image](https://user-images.githubusercontent.com/58434225/215912193-239abc7b-ebe1-47da-b538-b5abae5867ee.png)
**take snapshot**
![image](https://user-images.githubusercontent.com/58434225/215912403-5631a462-5098-4a62-b861-2d071526e119.png)
**swap to wan**
![image](https://user-images.githubusercontent.com/58434225/215912537-f30439cb-5341-450c-b41f-463000fdf765.png)
**set up manual connection**
![image](https://user-images.githubusercontent.com/58434225/215913357-7d53d052-3c42-4f78-a3a7-baa98593881d.png)
**set hostname**
![image](https://user-images.githubusercontent.com/58434225/215913620-ebd2f6d9-83ae-498a-8332-c2bf1a8452cd.png)
**proof of access to internet**
![image](https://user-images.githubusercontent.com/58434225/215913825-8d69cb85-8fc8-43c8-b154-fa853eebcb5d.png)

