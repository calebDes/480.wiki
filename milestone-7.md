**Create a Rocky 9.1 Base VM**

![image](https://user-images.githubusercontent.com/58434225/234405523-ae5eb57a-1595-4303-aa6f-dc1c396a7101.png)
![image](https://user-images.githubusercontent.com/58434225/234408032-6a695bdc-7865-49c0-a0c8-14007802e2ca.png)
![image](https://user-images.githubusercontent.com/58434225/234416199-ca211dcb-e4b5-45a9-9eb6-da3d7db2a8b9.png)

* wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh
* chmod 777 rhel-sealer.sh
* sudo ./rhel-sealer.sh

**DHCP Services on fw-blue1 and a static (or dynamic) route on 480-fw**

480-fw static route

![image](https://user-images.githubusercontent.com/58434225/234715019-c2ecceed-d201-4df2-a842-678c2687552a.png)

![image](https://user-images.githubusercontent.com/58434225/234732128-c84c9609-a2cd-487e-a687-c908c9bda053.png)

![image](https://user-images.githubusercontent.com/58434225/234738048-6729c5e0-421d-414a-97c7-b57e89596598.png)

![image](https://user-images.githubusercontent.com/58434225/234732487-bb4bdd08-1433-482f-9428-1e0ef818e644.png)

used my cloner function to create 3 linked rocky clones that appear on the 480_lan dhcp

![image](https://user-images.githubusercontent.com/58434225/235560637-7ed6f0a1-d5dd-44d7-833f-815743c1d8f8.png)

![image](https://user-images.githubusercontent.com/58434225/235560915-9e2aeec8-2f1b-4d18-828f-c64747da4a50.png)

![image](https://user-images.githubusercontent.com/58434225/235560967-6fb671aa-4186-4635-b0e7-e45da05367c1.png)

![image](https://user-images.githubusercontent.com/58434225/235561029-1753b7d8-398c-43c6-add8-902244742400.png)


**7.3 Post Provisioning Rocky-1-3 with Ansible**

get ssh-pub key

view the linux.yaml file and rocky-play.yml in my code to see the configuration

![image](https://user-images.githubusercontent.com/58434225/235573191-a8129938-16ae-44ff-82a6-5c24f3f9210d.png)

![image](https://user-images.githubusercontent.com/58434225/235577014-ae18bfdc-0e32-4da8-8327-f7fbc916b76d.png)
![image](https://user-images.githubusercontent.com/58434225/235577148-3445897b-6d97-46a7-a461-49baf7a9c5e0.png)

![image](https://user-images.githubusercontent.com/58434225/235577207-1a1c6c2c-acae-463b-9b4b-8317b1bf9c34.png)
![image](https://user-images.githubusercontent.com/58434225/235577262-9cc74dd8-06f5-42b1-9765-ebd6a6cf5eaa.png)
![image](https://user-images.githubusercontent.com/58434225/235577306-5dc17366-1ca0-4846-a1b1-0feecef46a29.png)

**7.4  Post Provisioning Ubuntu 1-2 with Ansible**

created two ubuntu servers ubuntu-1/ubuntu-2:

followed these steps then cloned

https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server

ran play book

![image](https://user-images.githubusercontent.com/58434225/235817703-24b69a51-236a-4c31-82f4-e92c19046ef1.png)
![image](https://user-images.githubusercontent.com/58434225/235817660-9d9c6aed-dcb8-43da-a4dc-6ccc89b7ff3b.png)

new ips

![image](https://user-images.githubusercontent.com/58434225/235817751-4b585675-b463-4b00-b11a-ababe776dcfc.png)





