### Create two VMs (Server, Client) in Vmware Workstation both belong to the same Subnet
- Create the virtual machines, I choose Alma minimal operating system and configure the settings as needed (CPU, RAM, disk size).
- Install packages in server: nginx for webserver, bind for DNS, tftp for TFTP, dhcp for DHCP(default installed).
#### Network Segmentation
- Configure the network adapter to use "Custom: Specific virtual network", I selected Custom(VMnet0).
- Disable DHCP in VMware Network Settings under Edit > Virtual Network Editor.
- Configure static IP addresses manually.
- - Server: IP address: 192.168.1.10, Subnet mask: 255.255.255.0, Default gateway: 192.168.1.1
- - Client: IP address: 192.168.1.20, Subnet mask: 255.255.255.0, Default gateway: 192.168.1.1
- Ensure that both virtual machines can ping each other to verify connectivity within the same subnet.

### Create a DHCP Server
yum install