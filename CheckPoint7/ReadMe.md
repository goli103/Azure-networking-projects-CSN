

# Checkpoint7 Submission


| **Information**        |                              |
| :-----------           | :-----------                  |
|**COURSE INFORMATION** | **_CSN400NAA_**              |
| **STUDENT’S NAME**  | **_Golnaz_**         |
 


 
## Table of Contents

-  [Part A - Creating and Configuring VMs - Using Portal](#part-a---creating-and-configuring-vms---using-portal)
  
-  [Part B - Enable IP Forwarding - Using Portal](#part-b---enable-ip-forwarding---using-portal)

-  [Part C - Basic Connectivity - VM Configuration](#part-c---basic-connectivity---vm-configuration)
  
-  [Part D - Creating and Configuring VM Images - Using Portal](#part-d---creating-and-configuring-vm-images---using-portal)
  
-  [Part E - Azure Cost Analysis Charts](#part-e---azure-cost-analysis-charts)

-  [Part F - Create Customized Azure Dashboard](#part-f---create-customized-azure-dashboard)
- -----

Go to top



###  Part A - Creating and Configuring VMs - Using Portal

### Questions 

<details><summary>✨Part-A Questions</summary>

✨1- What is the difference between Windows machine NSG and Linux machine NSG rules? Why? Describe the difference? Do you need a rule for ssh or rdp? What happens if you delete specific ssh and rdp rules?

```
✨Windows machine NSG (Network Security Group) rules and Linux machine NSG rules are diffrent in the protocols and ports used  for remote access of each operating system 
For example, for linux machine NSG we need ssh or secure shell for connecting remotely which means an inbound NSG rule needed with the protocol  TCP and the destination port set to 22 which is the default port for SSh.
This is while for the windows machine NSG, RDP rules should be created and that is and inbound NSG rule  with the protocol  TCP and the destination port set to 3389 which is the default port for RDP. Without these rules the connection to this systems will be blocked.

```   
 
   
</details>

✨A-2: Working from Azure Bash CLI in Portal to get a list of VM, NSG, NIC, and Disks. 

## Embeded command results-part A-List of VM, NSG, NIC, and Disks

<details><summary><span style="color:red;">List of VM, NSG, NIC, and Disks <span></summary>


```
✨az vm list -g $RG -o table

Name    ResourceGroup      Location    Zones
------  -----------------  ----------  -------
LR-81   Student-RG-954521  canadaeast
LS-81   Student-RG-954521  canadaeast
WC-81   Student-RG-954521  canadaeast
WS-81   Student-RG-954521  canadaeast



✨az network nic list -g $RG -o table

EnableAcceleratedNetworking    EnableIPForwarding    Location    MacAddress         Name      NicType    Primary    ProvisioningState    ResourceGroup      ResourceGuid                          VnetEncryptionSupported
-----------------------------  --------------------  ----------  -----------------  --------  ---------  ---------  -------------------  -----------------  ------------------------------------  -------------------------
False                          True                  canadaeast  60-45-BD-CD-3D-71  lr-81690  Standard   True       Succeeded            Student-RG-954521  6b88c6eb-1630-48c9-bd48-424f4630d083  False
False                          False                 canadaeast  00-0D-3A-F4-90-6B  ls-81172  Standard   True       Succeeded            Student-RG-954521  7a48f306-5070-4693-9b0f-bfb39f1f4c8f  False
False                          False                 canadaeast  60-45-BD-CD-3D-DB  wc-8177   Standard   True       Succeeded            Student-RG-954521  c8d9cbf1-574c-4094-bb10-1074dea97fb1  False
False                          False                 canadaeast  00-22-48-6D-87-2A  ws-81902  Standard   True       Succeeded            Student-RG-954521  f4c7fecd-c7b5-4eb0-a60b-3628b90fe8a7  False



✨az network nsg list -g $RG -o table

Location    Name       ProvisioningState    ResourceGroup      ResourceGuid
----------  ---------  -------------------  -----------------  ------------------------------------
canadaeast  LR-81-nsg  Succeeded            Student-RG-954521  75dd0dac-1878-46d3-a30a-b9633cfe5154
canadaeast  LR-NSG-81  Succeeded            Student-RG-954521  43e69ac9-f536-49c8-ad64-77ff36d1c87d
canadaeast  LS-81-nsg  Succeeded            Student-RG-954521  315497fb-ec3c-46aa-a7d6-716106b017cc
canadaeast  LS-NSG-81  Succeeded            Student-RG-954521  c37b0379-c060-444c-b38e-583f1d16e4b6
canadaeast  WC-81-nsg  Succeeded            Student-RG-954521  066a7771-6dff-42cd-838e-5302b82ffc7f
canadaeast  WC-NSG-81  Succeeded            Student-RG-954521  772fe6e1-8957-4720-a85b-c015b8c82841
canadaeast  WS-81-nsg  Succeeded            Student-RG-954521  098f390a-a64b-4985-8dc1



✨az disk list -g $RG -o table

Name                                             ResourceGroup      Location    Zones    Sku           OsType    SizeGb    ProvisioningState
-----------------------------------------------  -----------------  ----------  -------  ------------  --------  --------  -------------------
LR-81_disk1_fe16a87b42e74576951b536ed2a1cb0f     Student-RG-954521  canadaeast           Standard_LRS  Linux     64        Succeeded
LS-81_OsDisk_1_63f0d9a949e14a2d8d48207ba42a235d  Student-RG-954521  canadaeast           Standard_LRS  Linux     64        Succeeded
WC-81_disk1_57ab612752744664951e1fca816300db     Student-RG-954521  canadaeast           Standard_LRS  Windows   127       Succeeded
WS-81_OsDisk_1_f1784f98941749308a1465ff1273a6a8  Student-RG-954521  canadaeast           Standard_LRS  Windows   127       Succeeded
```
</details>


###  Part B - Enable IP Forwarding - Using Portal


✨1. Check the status of ip-forwarding using the command az network nic ip-config show with output format as json. Include only the command not output including the --query you used in your submission.

```
 creating variable for resource group

RG="Student-RG-954521"

az network nic ip-config show --resource-group $RG --name ipconfig1 --nic-name lr-81690 --query "IpForwarding" -o json
```

✨2.When your output format is json, which property shows the status of the ip-forwarding attribute? Embed only the property that shows the status of ip-forwarding.

```

✨"enableIpForwarding" property  represents the status of IP forwarding for the specified network interface IP configuration.
also 

✨queryings  "Enable IP_Forwarding" or --ip-forwarding property shows the IP forwarding status 
```
✨3. Check if the IP forwarding in NIC is enabled using Azure bash. Hint: az network nic show -g <rg-name> -n <nic-name> --query "enableIpForwarding"
   
```

✨az network nic ip-config show --resource-group $RG --name ipconfig1 --nic-name lr-81690 --query "enableIpForwarding"

out put to jason 

✨az network nic ip-config show --resource-group $RG --name ipconfig1 --nic-name lr-81690 --query "enableIpForwarding" -o json

```


### Part C - Basic Connectivity - VM Configuration


 ✨1. In configuring your Linux VMs, for the step "Remove the firewalld service", which command will you be using?

 ``` 
 ✨sudo yum remove firewalld
```


✨2. In configuring your Linux VMs, what command do you use to check the status of iptabels?

```
[goliuser@LR-81 ~]$ sudo systemctl status firewalld
Unit firewalld.service could not be found.
```
✨3.How can you make iptables service start automatically after reboot on CenOS/RHEL8?Hint: RHEL7: How to disable Firewalld and use Iptables instead
```
✨1.sudo systemctl stop firewalld
✨2.sudo systemctl disable firewalld
✨3.sudo systemctl enable iptables
✨4.sudo systemctl start iptables

```

    
✨4. Run a command in LR-xx that shows all iptables chains with their order number. What is the default setting? Include both the command and its output in your submission. How could you improve these settings to be less vulnerable to attacks?

```
✨iptables installed enables and started: 

[goliuser@LR-81 ~]$ sudo systemctl status iptables
● iptables.service - IPv4 firewall with iptables
   Loaded: loaded (/usr/lib/systemd/system/iptables.service; enabled; vendor preset: disabled)
   Active: active (exited) since Fri 2023-07-07 05:38:43 UTC; 28s ago
 Main PID: 33011 (code=exited, status=0/SUCCESS)
    Tasks: 0 (limit: 23627)
   Memory: 0B
   CGroup: /system.slice/iptables.service



[goliuser@LS-81 ~]$
✨ sudo systemctl status iptables
● iptables.service - IPv4 firewall with iptables
   Loaded: loaded (/usr/lib/systemd/system/iptables.service; enabled; vendor preset: disabled)
   Active: active (exited) since Fri 2023-07-07 05:42:07 UTC; 15s ago
  Process: 32811 ExecStart=/usr/libexec/iptables/iptables.init start (code=exited, status=0/SUCCESS)
 Main PID: 32811 (code=exited, status=0/SUCCESS)

Jul 07 05:42:07 LS-81 systemd[1]: Starting IPv4 firewall with iptables...
Jul 07 05:42:07 LS-81 iptables.init[32811]: iptables: Applying firewall rules: [  OK  ]
Jul 07 05:42:07 LS-81 systemd[1]: Started IPv4 firewall with iptables.

```

5.Run a command that shows the hostname in LR-XX and LX-XX. Embed the output in your submission.

### ✨LR-81

```

[goliuser@LR-81 ~]$✨ sudo iptables -L --line-numbers
Chain INPUT (policy ACCEPT)
num  target     prot opt source               destination
1    ACCEPT     all  --  anywhere             anywhere             state RELATED,ESTABLISHED
2    ACCEPT     icmp --  anywhere             anywhere
3    ACCEPT     all  --  anywhere             anywhere
4    ACCEPT     tcp  --  anywhere             anywhere             state NEW tcp dpt:ssh
5    REJECT     all  --  anywhere             anywhere             reject-with icmp-host-prohibited

Chain FORWARD (policy ACCEPT)
num  target     prot opt source               destination
1    REJECT     all  --  anywhere             anywhere             reject-with icmp-host-prohibited

Chain OUTPUT (policy ACCEPT)
num  target     prot opt source               destination

```
### ✨LS-81
```
[goliuser@LS-81 ~]$ ✨sudo iptables -L --line-numbers
Chain INPUT (policy ACCEPT)
num  target     prot opt source               destination
1    ACCEPT     all  --  anywhere             anywhere             state RELATED,ESTABLISHED
2    ACCEPT     icmp --  anywhere             anywhere
3    ACCEPT     all  --  anywhere             anywhere
4    ACCEPT     tcp  --  anywhere             anywhere             state NEW tcp dpt:ssh
5    REJECT     all  --  anywhere             anywhere             reject-with icmp-host-prohibited

Chain FORWARD (policy ACCEPT)
num  target     prot opt source               destination
1    REJECT     all  --  anywhere             anywhere             reject-with icmp-host-prohibited

Chain OUTPUT (policy ACCEPT)
num  target     prot opt source               destination

```

ip forwarding enabled status

```
✨sudo cat  /proc/sys/net/ipv4/ip_forward
1
```

✨LR-81 Hostname 
```
[goliuser@LS-81 ~]$✨ sudo hostnamectl set hostname  LS-81.CSN4002234.com
Unknown operation set.
[goliuser@LS-81 ~]$ ✨sudo hostnamectl set-hostname  LS-81.CSN4002234.com
[goliuser@LS-81 ~]$✨ sudo hostnamectl status
   Static hostname: LS-81.CSN4002234.com
         Icon name: computer-vm
           Chassis: vm
        Machine ID: 453c95589ac44adfa31654d4a34fb87f
           Boot ID: ea22f3e7ed724ec4bf328b0ded2e0dda
    Virtualization: microsoft
  Operating System: Red Hat Enterprise Linux 8.7 (Ootpa)
       CPE OS Name: cpe:/o:redhat:enterprise_linux:8::baseos
            Kernel: Linux 4.18.0-425.13.1.el8_7.x86_64
      Architecture: x86-64
```

✨LR-81 Hostname 
```
[goliuser@LR-81 ~]$ ✨sudo hostnamectl set-hostname  LR-81.CSN4002234.com
[goliuser@LR-81 ~]$  ✨sudo hostnamectl status
   Static hostname: LR-81.CSN4002234.com
         Icon name: computer-vm
           Chassis: vm
        Machine ID: 453c95589ac44adfa31654d4a34fb87f
           Boot ID: bb24a77307f54f858aa5c1798fe358e9
    Virtualization: microsoft
  Operating System: Red Hat Enterprise Linux 8.7 (Ootpa)
       CPE OS Name: cpe:/o:redhat:enterprise_linux:8::baseos
            Kernel: Linux 4.18.0-425.13.1.el8_7.x86_64
      Architecture: x86-64
```


###  Part D - Creating and Configuring VM Images - Using Portal



✨1-Run a command in CLI that lists all your Custom Images. Hint: az image list .... Change the output format to table format and embed the answer in your submission.

```
✨az image list  --output  table
HyperVGeneration    Location    Name             ProvisioningState    ResourceGroup
------------------  ----------  ---------------  -------------------  -----------------
V2                  canadaeast  LR-81-ver-0.0.1  Succeeded            STUDENT-RG-954521
V2                  canadaeast  ls-81-ver-0.0.1  Succeeded            STUDENT-RG-954521
V2                  canadaeast  wc-81-ver-0.0.1  Succeeded            STUDENT-RG-954521
V2                  canadaeast  ws-81-ver-0.0.1  Succeeded            STUDENT-RG-954521

```

✨2-Delete your VMs after your work is completed. Run a command in CLI that lists all your VMs. Hint: az vm list .... Change the output format to table format and embed the answer in your submission.

```
 ✨az vm list   
[]
( the result returns as empty) 

```

✨3-Recreate all VMs from your images, and establish basic connectivity. How long the entire process took? How can you do this more efficiently?

```
✨There was a problem regarding recreating the vms from the image , however,  using scripts can help with the automation and recreating the images at the same time so that they are not to be deployed one by one manually. 
```

------

###  Part E - Azure Cost Analysis Charts

### Azure Cost Analysis Charts



| No. | Scope | Chart Type | VIEW Type |  Date Range | Group By | Granularity| Example |
|-|-|-|-|-|-|-|-|
|1|Student-RG-954521| Column (Stacked) | DailyCosts | Last 7 Days | Resource | Daily | <img src="images/daily-cost-barchart.png" alt="Daily Cost Barchart" style="float: left; margin-right: 10px;" /> |
|2|Student-RG-954521| Column (Stacked) | DailyCosts | Last 7 Days | Service | Daily | <img src="images/daily-cost-service-barchart.png" alt="Daily Cost Service-Barchart.png" style="float: left; margin-right: 10px;" /> |
|3|Student-RG-954521| Area| AccumulatedCosts | Last 7 Days | Resource | Accumulated | <img src="images/accumulated-resource-barchart.png" alt="Accumulated Resource Barchart" style="float: left; margin-right: 10px;" /> |
|4|Student-RG-954521| Pie Chart | NA | Last Month | Service Name | NA | <img src="images/service-name-piechart.png" alt="Service Name Piechart" style="float: left; margin-right: 10px;" /> |
|5|Student-RG-954521| Pie Chart | NA | Last Month | Service Family | NA | <img src="images/service-family-piechart.png" alt="Service Family Piechart" style="float: left; margin-right: 10px;" /> |
|6|Student-RG-954521| Pie Chart | NA | Last Month | Product | NA | <img src="./images/product-piechart.png" alt="Product Piechart" style="float: left; margin-right: 10px;" /> |


###  Part F - Create Customized Azure Dashboard



<img src="images/Azure Customized Dashboard.png" alt="Daily Cost Barchart" style="float: left; margin-right: 10px;" />




[Go to top](#go-to-top)