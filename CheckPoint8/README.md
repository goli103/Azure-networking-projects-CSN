
# Checkpoint8 Submission


| **Information**        |                              |
| :-----------           | :-----------                  |
|**COURSE INFORMATION** | **_CSN400NAA_**              |
| **STUDENT’S NAME**  | **_Golnaz **     |




### Table of Contents

1. [Part A - Creating and Configuring VMs - Using Azure CLI Scripts](#part-a---creating-and-configuring-vms---using-azure-cli-scripts)
2. [Part B - Basic Connectivity - Linux VMs Firewall Setting](#part-b---basic-connectivity---linux-vms-firewall-setting)
3. [Part C - Azure Cost Analysis Charts](#part-c---azure-cost-analysis-charts)

-----
### Part A - Creating and Configuring VMs - Using Azure CLI Scripts

1. Get a list of your VM, NSG, NIC, and Disks using Azure CLI in table format. Do not include screenshots, just embed the output in **table** format in your submission.

## Embeded command results-part A-List of VM, NSG, NIC, and Disks

<details><summary><span style="color:red;">List of VM, NSG, NIC, and Disks <span></summary>

```
az vm list -g Student-RG-954521 --out table
Name    ResourceGroup      Location    Zones
------  -----------------  ----------  -------
LR-81   Student-RG-954521  canadaeast
LS-81   Student-RG-954521  canadaeast
WC-81   Student-RG-954521  canadaeast
WS-81   Student-RG-954521  canadaeast
```
```
az network nic list -g $RG --out  table
EnableAcceleratedNetworking    EnableIPForwarding    Location    MacAddress         Name    NicType    Primary    ProvisioningState    ResourceGroup      ResourceGuid                          VnetEncryptionSupported
-----------------------------  --------------------  ----------  -----------------  ------  ---------  ---------  -------------------  -----------------  ------------------------------------  -------------------------
False                          False                 canadaeast  60-45-BD-CD-6B-57  lr-81   Standard   True       Succeeded            Student-RG-954521  237ae41c-39e9-4870-9cfd-0a92dc5a567d  False
False                          False                 canadaeast  00-0D-3A-F4-14-9B  ls-81   Standard   True       Succeeded            Student-RG-954521  918b49a8-7201-4f1b-93cb-5515c77ea855  False
False                          False                 canadaeast  00-0D-3A-09-E7-AD  wc-81   Standard   True       Succeeded            Student-RG-954521  0bf16ed6-8af5-4363-a39d-db322597068c  False
False                          False                 canadaeast  00-0D-3A-0A-48-C2  ws-81   Standard   True       Succeeded            Student-RG-954521  89cdf3f0-cf39-4b64-af1c-59e6b935a85f  False
```

```
az network nsg list -g $RG -o table
Location    Name        ProvisioningState    ResourceGroup      ResourceGuid
----------  ----------  -------------------  -----------------  ------------------------------------
canadaeast  LR-81-nsg   Succeeded            Student-RG-954521  75dd0dac-1878-46d3-a30a-b9633cfe5154
canadaeast  LR-NSG-81   Succeeded            Student-RG-954521  43e69ac9-f536-49c8-ad64-77ff36d1c87d
canadaeast  LS-81-nsg   Succeeded            Student-RG-954521  315497fb-ec3c-46aa-a7d6-716106b017cc
canadaeast  LS-NSG-81   Succeeded            Student-RG-954521  c37b0379-c060-444c-b38e-583f1d16e4b6
canadaeast  LS81nsg833  Succeeded            Student-RG-954521  55749741-c29b-4323-b005-d03987194f81
canadaeast  WC-81-nsg   Succeeded            Student-RG-954521  066a7771-6dff-42cd-838e-5302b82ffc7f
canadaeast  WC-NSG-81   Succeeded            Student-RG-954521  772fe6e1-8957-4720-a85b-c015b8c82841
canadaeast  WS-81-nsg   Succeeded            Student-RG-954521  098f390a-a64b-4985-8dc1-557200dc75ec
canadaeast  WS-NSG-81   Succeeded            Student-RG-954521  181441ed-0078-4252-9b54-dcbe9e0f0e74
```

```

az network nsg list -g $RG -o table
Location    Name        ProvisioningState    ResourceGroup      ResourceGuid
----------  ----------  -------------------  -----------------  ------------------------------------
canadaeast  LR-81-nsg   Succeeded            Student-RG-954521  75dd0dac-1878-46d3-a30a-b9633cfe5154
canadaeast  LR-NSG-81   Succeeded            Student-RG-954521  43e69ac9-f536-49c8-ad64-77ff36d1c87d
canadaeast  LS-81-nsg   Succeeded            Student-RG-954521  315497fb-ec3c-46aa-a7d6-716106b017cc
canadaeast  LS-NSG-81   Succeeded            Student-RG-954521  c37b0379-c060-444c-b38e-583f1d16e4b6
canadaeast  LS81nsg833  Succeeded            Student-RG-954521  55749741-c29b-4323-b005-d03987194f81
canadaeast  WC-81-nsg   Succeeded            Student-RG-954521  066a7771-6dff-42cd-838e-5302b82ffc7f
canadaeast  WC-NSG-81   Succeeded            Student-RG-954521  772fe6e1-8957-4720-a85b-c015b8c82841
canadaeast  WS-81-nsg   Succeeded            Student-RG-954521  098f390a-a64b-4985-8dc1-557200dc75ec
canadaeast  WS-NSG-81   Succeeded            Student-RG-954521  181441ed-0078-4252-9b54-dcbe9e0f0e74

```
```
az disk list -g $RG -o table
Name                                             ResourceGroup      Location    Zones    Sku              OsType    SizeGb    ProvisioningState
-----------------------------------------------  -----------------  ----------  -------  ---------------  --------  --------  -------------------
LR-81_disk1_9d48947e41804e39b381367cb81b70af     Student-RG-954521  canadaeast           StandardSSD_LRS  Linux     64        Succeeded
LS-81_OsDisk_1_8e87d3ca949741dcb58d74f56387ab2a  Student-RG-954521  canadaeast           StandardSSD_LRS  Linux     64        Succeeded
WC-81_disk1_5b1d732904854f0ca5010886e4ba3f33     Student-RG-954521  canadaeast           StandardSSD_LRS  Windows   127       Succeeded
WS-81_OsDisk_1_609f43c1687743a7986e85a5957ed723  Student-RG-954521  canadaeast           StandardSSD_LRS  Windows   127       Succeeded
```


</details>


1. Why are you creating NIC separate from VM? What happens when you delete a VM, is that attached NIC automatically deleted? Why?
```
    we can use Nic with other Vms so that that we can keep the network configuration  and ips we have configured  with any vm creation in the furure. 

    it is not deleted automatiaclly if not scripted or  the choice is checked in the portal. 

```



2. When you created VMs from Portal can you use an existing NIC? Do you consider this a limitation in working from Portal for VM creation?
   
```
azure portal allows using an existing nic however you can't change the configuration and it is used "as is" 
it is beneficial since it can keep the network configuration but cant be changed.



```




1. What rules did we add to Network Security Groups (NSG)? What does each rule do?
``` 
we added tcp  RDP port 3389 for windows and ssh port 22 connectivity to linux vms . both rules allow remote connectivity to VMs.
```



2. Run a command in CLI that lists all your Custom Images. Change the output format to table format and embed the answer in your submission.

```
Custom Managed Images created without error!
END!
Iamge List
az image 
list -g $RG --out table 
HyperVGeneration    Location    Name             ProvisioningState    ResourceGroup
------------------  ----------  ---------------  -------------------  -----------------
V2                  canadaeast  LR-81-ver-0.0.1  Succeeded            Student-RG-954521
V2                  canadaeast  lr-81-ver-8      Succeeded            Student-RG-954521
V2                  canadaeast  ls-81-ver-0.0.1  Succeeded            Student-RG-954521
V2                  canadaeast  ls-81-ver-8      Succeeded            Student-RG-954521
V2                  canadaeast  wc-81-ver-0.0.1  Succeeded            Student-RG-954521
V2                  canadaeast  wc-81-ver-8      Succeeded            Student-RG-954521
V2                  canadaeast  ws-81-ver-0.0.1  Succeeded            Student-RG-954521
V2                  canadaeast  ws-81-ver-8      Succeeded            Student-RG-954521

---------------------------------------------------

```



6. Delete your VMs using the proper script after your work is completed. Run a command in CLI that lists all your VMs. 

```
az vm list 
[]
```




7. Get a list of your VM, NSG, NIC, and Disks using Azure CLI in table format. Which ones are empty? Do not include screenshots, just embed the output in **table** format in your submission.

```
az network nsg list -g $RG --out table
Location    Name        ProvisioningState    ResourceGroup      ResourceGuid
----------  ----------  -------------------  -----------------  ------------------------------------
canadaeast  LR-81-nsg   Succeeded            Student-RG-954521  75dd0dac-1878-46d3-a30a-b9633cfe5154
canadaeast  LR-NSG-81   Succeeded            Student-RG-954521  43e69ac9-f536-49c8-ad64-77ff36d1c87d
canadaeast  LS-81-nsg   Succeeded            Student-RG-954521  315497fb-ec3c-46aa-a7d6-716106b017cc
canadaeast  LS-NSG-81   Succeeded            Student-RG-954521  c37b0379-c060-444c-b38e-583f1d16e4b6
canadaeast  LS81nsg833  Succeeded            Student-RG-954521  55749741-c29b-4323-b005-d03987194f81
canadaeast  WC-81-nsg   Succeeded            Student-RG-954521  066a7771-6dff-42cd-838e-5302b82ffc7f
canadaeast  WC-NSG-81   Succeeded            Student-RG-954521  772fe6e1-8957-4720-a85b-c015b8c82841
canadaeast  WS-81-nsg   Succeeded            Student-RG-954521  098f390a-a64b-4985-8dc1-557200dc75ec
canadaeast  WS-NSG-81   Succeeded            Student-RG-954521  181441ed-0078-4252-9b54-dcbe9e0f0e74

```
```
az network nic list -g $RG --out  table
EnableAcceleratedNetworking    EnableIPForwarding    Location    MacAddress         Name    NicType    ProvisioningState    ResourceGroup      ResourceGuid                          VnetEncryptionSupported
-----------------------------  --------------------  ----------  -----------------  ------  ---------  -------------------  -----------------  ------------------------------------  -------------------------
False                          True                  canadaeast  60-45-BD-CD-6B-57  lr-81   Standard   Succeeded            Student-RG-954521  237ae41c-39e9-4870-9cfd-0a92dc5a567d  False
False                          False                 canadaeast  00-0D-3A-F4-14-9B  ls-81   Standard   Succeeded            Student-RG-954521  918b49a8-7201-4f1b-93cb-5515c77ea855  False
False                          False                 canadaeast  00-0D-3A-09-E7-AD  wc-81   Standard   Succeeded            Student-RG-954521  0bf16ed6-8af5-4363-a39d-db322597068c  False
False                          False                 canadaeast  00-0D-3A-0A-48-C2  ws-81   Standard   Succeeded            Student-RG-954521  89cdf3f0-cf39-4b64-af1c-59e6b935a85f  False

```
```
az disk list -g $RG -o table
(empty result)

```
-------

### Part B - Basic Connectivity - Linux VMs Firewall Setting



☀️ Embed the below content in your submission:

1. Run commands that show the status of the Apache server and MariDB server in your `LS-xx`. Embed the output as a `bash` snippet.

[goliuser@LS-81 ~]$
```bash:
sudo systemctl status mariadb
Unit mariadb.service could not be found.

```

```bash:

sudo systemctl status httpd
Unit httpd.service could not be found.
```


2. Run a command in `LR-xx` that show `iptables` chains. What is the default setting? How could you improve these settings to be less vulnerable to attacks?

```
the default iptable rules accept any incoming and outgoing traffic . Therfore using port forwarding and allowing traffic from and to only specific port numbers can enhance the security of our networks ```
 ```  

```
 sudo iptables -nvL --line-numbers                                            LR-81.CSN4002234.com: Fri Jul 14 01:13:41 2023
Chain INPUT (policy ACCEPT 21080 packets, 330M bytes)
num   pkts bytes target     prot opt in     out     source               destination
1    13560 2922K ACCEPT     tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            state RELATED,ESTABLISHED
2        0     0 ACCEPT     icmp --  *      *       0.0.0.0/0            0.0.0.0/0
3        0     0 ACCEPT     all  --  lo     *       0.0.0.0/0            0.0.0.0/0
4        0     0 ACCEPT     tcp  --  *      *       10.27.81.0/24        0.0.0.0/0            state NEW tcp dpt:22
5       92 47549 LOG        all  --  *      *       0.0.0.0/0            0.0.0.0/0            limit: avg 10/sec burst 5 LOG flags 0 level 4 prefix "TO_DROP_INPUT"
6       92 47549 DROP       all  --  *      *       0.0.0.0/0            0.0.0.0/0

Chain FORWARD (policy ACCEPT 0 packets, 0 bytes)
num   pkts bytes target     prot opt in     out     source               destination
1     4140  244K ACCEPT     tcp  --  *      *       10.27.81.0/24        172.17.81.32/27      tcp dpt:22
2     4705  838K ACCEPT     tcp  --  *      *       172.17.81.32/27      10.27.81.0/24        tcp spt:22
3        0     0 ACCEPT     tcp  --  *      *       10.27.81.0/24        172.17.81.32/27      tcp dpt:3389
4        0     0 ACCEPT     tcp  --  *      *       172.17.81.32/27      10.27.81.0/24        tcp spt:3389
5        0     0 LOG        all  --  *      *       0.0.0.0/0            0.0.0.0/0            limit: avg 10/sec burst 5 LOG flags 0 level 4 prefix "TO_DROP_FORWARD"
6        0     0 DROP       all  --  *      *       0.0.0.0/0            0.0.0.0/0

Chain OUTPUT (policy ACCEPT 22451 packets, 4398K bytes)
num   pkts bytes target     prot opt in     out     source               destination
1    17946 4111K ACCEPT     all  --  *      *       0.0.0.0/0            0.0.0.0/0





```



1. Run a command that shows the hostname in `LR-XX` and `LX-XX` and embed the output in your submission.

LR-81 hostname 

```
 sudo hostnamectl status
   Static hostname: LR-81.CSN4002234.com
         Icon name: computer-vm
           Chassis: vm
        Machine ID: c30654a8e7de4cd68b942774c4e1ccca
           Boot ID: 709adff01ce54234ac7a61812655f3ae
    Virtualization: microsoft
  Operating System: Red Hat Enterprise Linux 8.8 (Ootpa)
       CPE OS Name: cpe:/o:redhat:enterprise_linux:8::baseos
            Kernel: Linux 4.18.0-477.10.1.el8_8.x86_64
      Architecture: x86-64
```
Ls-81 hostname 

```
sudo hostnamectl status
   Static hostname: LS-81.CSN4002234.com
         Icon name: computer-vm
           Chassis: vm
        Machine ID: c30654a8e7de4cd68b942774c4e1ccca
           Boot ID: e7f66cb315514dfab17b00d56439f84b
    Virtualization: microsoft
  Operating System: Red Hat Enterprise Linux 8.8 (Ootpa)
       CPE OS Name: cpe:/o:redhat:enterprise_linux:8::baseos
            Kernel: Linux 4.18.0-477.10.1.el8_8.x86_64
      Architecture: x86-64

```




2. Submit your `lr_iptables.txt` and `ls_iptables.txt` files. **Do not** embed them in your `README.md`, just add it in your folder and give a hyperlink.


5. Test your firewall settings and your configurations for basic `ssh` and `rdp` connectivity between your Desktop Client and Linux Server `LS-xx` and Windows Server `WS-xx` a few times.


```
```

-------

### Part C - Azure Cost Analysis Charts

1. Follow the instructions and create a Cost Analysis table similar to sample given to you and embed it in your submission. 



| No. | Scope | Chart Type | VIEW Type |  Date Range | Group By | Granularity| Example |
|-|-|-|-|-|-|-|-|
|1|Student-RG-954521| Column (Stacked) | DailyCosts | Last 7 Days | Resource | Daily | <img src="Images/daily-cost-barchart.png" alt="Daily Cost Barchart" style="float: left; margin-right: 10px;" /> |
|2|Student-RG-954521| Column (Stacked) | DailyCosts | Last 7 Days | Service | Daily | <img src="Images/daily-cost-service-barchart.png" alt="Daily Cost Service-Barchart.png" style="float: left; margin-right: 10px;" /> |
|3|Student-RG-954521| Area| AccumulatedCosts | Last 7 Days | Resource | Accumulated | <img src="Images/accumulated-resource-barchart.png" alt="Accumulated Resource Barchart" style="float: left; margin-right: 10px;" /> |
|4|Student-RG-954521| Pie Chart | NA | Last Month | Service Name | NA | <img src="Images/service-name-piechart.png" alt="Service Name Piechart" style="float: left; margin-right: 10px;" /> |
|5|Student-RG-954521| Pie Chart | NA | Last Month | Service Family | NA | <img src="Images/service-family-piechart.png" alt="Service Family Piechart" style="float: left; margin-right: 10px;" /> |
|6|Student-RG-954521| Pie Chart | NA | Last Month | Product | NA | <img src="Images/product-piechart.png" alt="Product Piechart" style="float: left; margin-right: 10px;" /> |




2. Embed a screenshot of your Customized dashboard after finishing this assignment. It must show there all VMs or disks are deleted.

<img src="Images/dashboard.png" alt="Daily Cost Barchart" style="float: left; margin-right: 10px;" />





-------

