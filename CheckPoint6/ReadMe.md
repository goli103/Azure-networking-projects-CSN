# Checkpoint6 Submission


| **Information**        |                              |
| :-----------           | :-----------                  |
|**COURSE INFORMATION** | **_CSN400NAA_**              |
| **Golnaz *     ||

 ----------
### Table of Contents 

 - [Part A - Creating Network Resources using Azure CLI](#part-a---creating-network-resources-using-azure-cli)
 - [Part B - Working in Azure CLI Bash](#part-b---working-in-azure-cli-bash)
 - [Part C - Network Review Questions](#part-c---network-review-questions)
 - [Part D - Creating Virtual Machines](#part-d---creating-virtual-machines)




### Part A - Creating Network Resources using Azure CLI

 [network_config_test.sh.log](https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/CheckPoint6/log%20files/network_config_test.log)

<details><summary>network_config_test.sh</summary>

```
     ___  ___                __    __
    /     |__   |\ |  |_|   |  |  |  |
    \___   __|  | \|    |   |__|  |__|

---------------------------------------------------
---------------------------------------------------

Loading variables:
network_config.sh
Loaded variabes without error
---------------------------------------------------
Configurations:
RG_NAME: Student-RG-954521
LOCATION: canadaeast
ID: 81

---------------------------------------------------
Networking - Virtual Networks

Student_vnet_name: Student-954521-vnet
Router_vnet_name: Router-81
Server_vnet_name: Server-81
Student_vnet_address: 10.27.81.0/24
Router_vnet_address: 192.168.81.0/24
Server_vnet_address: 172.17.81.0/24

---------------------------------------------------
Networking - Virtual Networks - Subnets

Client_Subnet_list:
Virtual-Desktop-Client


Router_Subnets_list:
SN1
192.168.81.32/27
SN2
192.168.81.64/27
SN3
192.168.81.96/27
SN4
192.168.81.128/27

Server_Subnets_list:
SN1
172.17.81.32/27
SN2
172.17.81.64/27
SN3
172.17.81.96/27
SN4
172.17.81.128/27
---------------------------------------------------
Networking - Virtual Networks - Network Peerings

Peering: RoutertoStudent
Peering: StudenttoRouter
Peering: RoutertoServer
Peering: ServertoRouter
---------------------------------------------------
Networking - Route Tables

RT_Name: RT-81
---------------------------------------------------
Networking - Route Tables - Routes

Route-to-Server
Route-to-Desktop
---------------------------------------------------
Checking status for Resource Group: Student-RG-954521
exists!
Resource groups:
Name               Location    Status
-----------------  ----------  ---------
Bastion_RG         canadaeast  Succeeded
NetworkWatcherRG   canadaeast  Succeeded
Student-RG-954521  canadaeast  Succeeded

---------------------------------------------------
Network Config Test Ended without error!
END!
```
</details>


- Script list

<details><summary>scripts used in this part</summary> 

| Script Name | Description |
| - | - |
| [network_config.sh](https://github.com/CSN400-2234-Azure-Project/CSN400-Capstone-Public/tree/main/CP6-Scripts/bash-scripts/network_config.sh) | defines all variables used in backend network creation |
| [network_config_test.sh](https://github.com/CSN400-2234-Azure-Project/CSN400-Capstone-Public/tree/main/CP6-Scripts/bash-scripts/network_config_test.sh) | tests variable configuration and resource_group |
| [vnet_create.sh](https://github.com/CSN400-2234-Azure-Project/CSN400-Capstone-Public/tree/main/CP6-Scripts/bash-scripts/vnet_create.sh) | creates all VNETs and Subnets |
| [route_table_create.sh](https://github.com/CSN400-2234-Azure-Project/CSN400-Capstone-Public/tree/main/CP6-Scripts/bash-scripts/route_table_create.sh) | creates Route Tables, Routes, and associations |
|||

</details>

### ✨ Questions-A

<details open><summary> Answer to questions</summary><blockquote>Time to answer</blockquote>

1. "In 'network_config_test.sh' what does `if [[ ! $(az group list -o tsv --query "[?name=='$RG_NAME']") ]]` do? Explain your answer".

`answer:`

 ```
 It checks  the status for Resource Groups, if it does not exist and the query is null it starts to create it .
```

2. "Why is it crucial to check if a resource exist before creating it? What bash syntax do you use to test this? How do you check if a `vnet` exists in `vnet_create.sh` "?


```
'az list' is a listing the resources we are looking for without details and with `az show ` we can query for specific resource or a specific characteristic regarding   resource  which can be queried accordingly 
in order not to overwrite the existing vnet it is necessary to check beforehand.
bash syntax to test:  

if [[ $(az network vnet list -g "Student-RG-954521" -o tsv --query "[?name=='Student-954521-vnet']") ]]
```

```
In table format: 

az network vnet list -g "Student-RG-954521" -o table --query "[?name=='Student-954521-vnet']"
Location    Name                 EnableDdosProtection    ProvisioningState    ResourceGuid                          ResourceGroup
----------  -------------------  ----------------------  -------------------  ------------------------------------  -----------------
canadaeast  Student-954521-vnet  False                   Succeeded            b0bfd43e-f31f-44db-91f9-7e6ea5fd5682  Student-RG-954521
```
3. What is the Azure CLI command to create `vnet`? Give the specific command as per your environment and unique ID configuration. What are the required and what are the optional parameters that you need to pass to it?

```
az network vnet create -g "Student-RG-954521" \
            --name "Student-954521-vnet" \
            --location "canadaeast" \
            --address-prefix "10.27.81.0/24"
```
Required Parameters:

    --name: The name of the virtual network.
    --resource-group: The name of the resource group where the virtual network will be created.
    --location: The Azure region for virtual network to be located.
    --address-prefixes: The address prefixes  for the virtual network.

Optional Parameters:

    --subnet-name: 
    The name of the subnet to create within the virtual network.
    --subnet-prefixes:  prefixes to be used for the subnet.
    --dns-servers:
     The DNS server IP addresses to be used for the virtual network.
    --tags:
     Tags that are going to be  associated with the virtual network.

4. What is the Azure CLI command to create `subnet`? Give the specific command as per your environment and unique ID configuration. What are the required and what are the optional parameters that you need to pass to it?

```
 az network vnet subnet create --name "Virtual-Desktop-Client" \
                        -g "Student-RG-954521" \
                        --vnet-name "Student-954521-vnet" \
                        --address-prefix "10.27.81.0/24"

```

```
Required Parameters:
    --name: The name of the subnet.
    --vnet-name: The name of the virtual network where the subnet will be created.
    --resource-group: The name of the resource group where the virtual network is located.
    --address-prefix: The address prefix for the subnet.

Optional Parameters:

    --network-security-group: The name or ID of the network security group to associate with the subnet.
    --route-table: The name or ID of the route table to associate with the subnet.
    --service-endpoints: Space-separated list of service endpoints to associate with the subnet.
    --delegations: Space-separated list of subnet delegations.
    --nat-gateway: The name or ID of the NAT gateway which is going to be associated with the subnet.
    
``` 
</details>


### Part B - Working in Azure CLI Bash

### ✨commands and questions and link to files
<details><summary>commands and questions and link to files</summary>
 `az group list --out table`

```
Name               Location    Status
-----------------  ----------  ---------
Bastion_RG         canadaeast  Succeeded
NetworkWatcherRG   canadaeast  Succeeded
Student-RG-954521  canadaeast  Succeeded   
```


1. Listing  all VNETs using `az network vnet list` command and send the output in `json` format to `vnet_list.json`file

[vnet_list.json]( https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/CheckPoint6/bash-scripts/vnet_list.json)

```

`az network vnet list > vnet_list.json` 


```


2. Getting the details of `default student vnet` using `az show` command and send the output in `json` format to
 `student_vnet.json` file
   

[student_vnet.json](https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/CheckPoint6/bash-scripts/vnet_list.json )

```
command :
az network vnet list -g  Student-RG-954521   > student_vnet.json

student_vnet.json
```
3. Listing all peerings using `az network vnet peering list` command and sending the output in `table` format to `peerings.tbl`file

[peerings.tbl file](https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/CheckPoint6/bash-scripts/peerings.tbl)

```

peerings.tbl embeded as well 

az network vnet peering list -g   Student-RG-954521  --vnet-name Student-954521-vnet --out table

AllowForwardedTraffic    AllowGatewayTransit    AllowVirtualNetworkAccess    DoNotVerifyRemoteGateways    Name                   PeeringState    PeeringSyncLevel    ProvisioningState    ResourceGroup      ResourceGuid                          UseRemoteGateways
-----------------------  ---------------------  ---------------------------  ---------------------------  ---------------------  --------------  ------------------  -------------------  -----------------  ------------------------------------  -------------------
True                     False                  True                         False                        Student-Bastion954521  Connected       FullyInSync         Succeeded            Student-RG-954521  b40b2453-507d-0cbb-3b67-d7c81f4ccef8  False
True                     False                  True                         False                        StudenttoRouter        Connected       FullyInSync         Succeeded            Student-RG-954521  a8162509-fde5-0571-3743-63b68ac5bfe4  False

```


4. Get the details of your `Router-XX` subnet `SN1` using `az show` command in `json` format and `query` it for details of subnet and rout associations. Only submit the specific property you are asked for. You will need to embed this in your `README.md` as per instructions.

[RouteR81subneTSN1.JSON](https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/CheckPoint6/bash-scripts/RouteR81subneTSN1.JSON)

```
RouteR81subneTSN1.JSON in table output 

az network vnet subnet show --name SN1 --vnet-name Router-81  -g Student-RG-954521 --out table

AddressPrefix     Name    PrivateEndpointNetworkPolicies    PrivateLinkServiceNetworkPolicies    ProvisioningState    ResourceGroup
----------------  ------  --------------------------------  -----------------------------------  -------------------  -----------------
192.168.81.32/27  SN1     Disabled                          Enabled                            
  Succeeded            Student-RG-954521



```

5. List all routes in `RT-xx`== `RT-81` using `az network route-table route list` command and send the output in `table` format to `route_list.tbl`file

[route_list.tbl](https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/CheckPoint6/bash-scripts/route_list.tbl)

```

az network route-table route list --route-table-name RT-81 -g Student-RG-954521 --out table 


AddressPrefix    HasBgpOverride    Name              NextHopIpAddress    NextHopType       ProvisioningState    ResourceGroup
---------------  ----------------  ----------------  ------------------  ----------------  -------------------  -----------------
172.17.81.32/27  False             Route-to-Server   192.168.81.36       VirtualAppliance  Succeeded            Student-RG-954521
10.27.81.0/24    False             Route-to-Desktop  192.168.81.36       VirtualAppliance  Succeeded            Student-RG-954521


```


6. Getting the details of route between  `Router-xx SN1` and `Server-xx SN` using `az network route-table route show` and sending the output in `json` format to `route_details.json`


[route_details.json](https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/CheckPoint6/bash-scripts/route_details.json)

```
az network route-table route show -g Student-RG-954521  --route-table-name RT-81 -n Route-to-Server -o table

AddressPrefix    HasBgpOverride    Name             NextHopIpAddress    NextHopType       ProvisioningState    ResourceGroup
---------------  ----------------  ---------------  ------------------  ----------------  -------------------  -----------------
172.17.81.32/27  False             Route-to-Server  192.168.81.36       VirtualAppliance  Succeeded            Student-RG-954521

```

7. (Optional) What CLI command will show you which subnet is associated to which route in route table? _(Hint: maybe start with 'az network vnet subnet show`)

```
az network vnet subnet show -g <resource-group-name> --vnet-name <vnet-name> --name <subnet-name> --route-table <route-table-name> --query "routeTableAssociation"

```
</details>

### Part C - Network Review Questions


### ✨Questions-C
<details open><summary> Answer to questions</summary><blockquote>Time to answer</blockquote>

1. What is Azure Virtual Network (VNET)? Elaborate in your own words, you may use diagrams if drawn by yourself.
   
```
Azure vnet is the service on azure that provides the clients with creating and handling virtual networks on azure cloud infrastructure so that an isolated environment is maintained for the azure resources and their network connections with other resources which can be compared to classic on prem networking . 

```
2. In the context of Hybrid Cloud architecture. How on-prem computers can access resources inside Azure virtual network?

```
A: 
In the case of Hybrid cloud either using Express route,  site to site,  point to site  vPN connections are maintained Virtual Netwark Gateways. 
```

3. What are the most important benefits of Azure Virtual Networks? Elaborate in your own words. Do not copy/paste from Azure Documentation. Itemized list of just benefit without proper elaboration will not receive any marks

```

A: 
Azure Virtual Networks maintain a secure, scalable, and customizable networking solution for cloud-based resources. in addition,  Azure Vnets   at the same time  help with controlling  network access, establishing  secure connections, integrating with other Azure services, while they ensure the availability and security of the  infrastructure.
 
By isolating the networks they can provide us woth security. we can control the network by the customizations available. At the same time it is scalable and can be scaled up or down to the need which also helps with cost efficiency as well. Therfore, they can  ensure availability based on needs with secure connectivity using NSG filtering and fire walls. like wise, Azure vnets  maintain redundancy and they automatically replicates Virtual Network's infrastructure  to fault domains so that resiliency and availability is garanteed.

```


4. What is the difference between Network Security Group (NSG) and Route-Tables?
```
A: As the name implies route tables manage the routing of network traffic in a Virtual Network. This is while NSG or network security groups are working as a basic firewall controlling  network traffic through allowing or denying  traffic to or from resources in a Virtual Network.

```
5. What is the difference between NSG and Firewalls?

 ```
 A:
 They are both security components of azure, the differnce is the level of protection they provide to network. While NSG provides a basic network protection, by denying  or allowing inbound and outbound traffic to azure resources at  the subnet or network interface level, firewalls act  an advanced  service on azure at application and network layer. They also provide threat intelligence and user-defined policies. Therefor, they can be used to secure multiple vnets on Azure in a centralized customizable manner. 
 
 ```  


6. What is a _hob-and-spoc_ network topology and how be deployed in Azure Cloud?

```
A:
 'A _hob-and-spoc_ network topology'  is  handling  common communication needs as well as security considerartions. It also addresses cost efficiency and controlls Azure subscription limitations. In this model IT jobs can be depoloyed individually to help with the workload . 
```
7. In working with Azure VNETs, do you need  to define gateways for Azure to route traffic between subnets?

```
A:
no it is  not nbeeded since it is defined by default to route traffic between subnets within the same VNET. In other words, Azure routes traffic between subnets within a VNET automatically.

```

8. When do you need to configure and use Virtual Network Gateways?

```
A: 
In case we need site to site connection  that is for example a connection needed between on prem resources and resources on azure or in hybrid cloud structure in which we have both on prem and  on cloud resources ,  in the case of  express route which is a private connection with higher bandwidth connectivity and when we have multiple azure regions that need to communicate we use Virtual Network Gateways.

```

### Part D - Creating Virtual Machines 

Links to all files created in this part plus embedding the output of Working in CLI Bash commands that show resource list

------


</details>   

### ✨Questions-D

<details open><summary> Answer to questions</summary><blockquote>Time to answer</blockquote>

 1. List all VMs and send the output in `table` format to `vm_list.tbl` file. What command did you use?

[vm_list.tbl](https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/CheckPoint6/bash-scripts/vm_list.tbl)

```
az vm list --out table > vm_list.tbl

Name    ResourceGroup      Location    Zones
------  -----------------  ----------  -------
LR-81   STUDENT-RG-954521  canadaeast
LS-81   STUDENT-RG-954521  canadaeast
WC-81   STUDENT-RG-954521  canadaeast
WS-81   STUDENT-RG-954521  canadaeast

```


1. Get the details of your `WC-81` using `az show` command and send the output in `json` format to `WC-81-details.json` file. What command did you use?

[WC-81-details.json](https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/CheckPoint6/bash-scripts/WC-81-details.json)

```
az vm show --name WC-81 -g Student-RG-954521  --output json > WC-81-details.json


 az vm show --name WC-81 -g Student-RG-954521  --out table
Name    ResourceGroup      Location    Zones
------  -----------------  ----------  -------
WC-81   Student-RG-954521  canadaeast

```



1. List all NSG using `az list` command and send the output in `table` format to `nsg_list.tbl`file. What command did you use?

[nsg_list.tbl](https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/CheckPoint6/bash-scripts/nsg_list.tbl)

```
 command used:

 az network nsg list --out table > nsg_list.tbl


az network nsg list --out table

Location    Name       ProvisioningState    ResourceGroup      ResourceGuid
----------  ---------  -------------------  -----------------  ------------------------------------
canadaeast  LR-NSG-81  Succeeded            Student-RG-954521  43e69ac9-f536-49c8-ad64-77ff36d1c87d
canadaeast  LS-NSG-81  Succeeded            Student-RG-954521  c37b0379-c060-444c-b38e-583f1d16e4b6
canadaeast  WC-NSG-81  Succeeded            Student-RG-954521  772fe6e1-8957-4720-a85b-c015b8c82841
canadaeast  WS-NSG-81  Succeeded            Student-RG-954521  181441ed-0078-4252-9b54-dcbe9e0f0e74

```
4. List all VMs after running `delete_all_vm.sh`  with the output in `table` format. What command did you use? How can you ensure all your VMs are deleted?


```
az vm list
[]

as shown the list is empty 

for ensuring a specific vm is deleted  for example we can use : 
az vm show --name WC-81  -g Student-RG-954521 

if it does mot exit it will give an error : 

(ResourceNotFound) The Resource 'Microsoft.Compute/virtualMachines/WC-81' under resource group 'Student-RG-954521' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix
Code: ResourceNotFound
Message: The Resource 'Microsoft.Compute/virtualMachines/WC-81' under resource group 'Student-RG-954521' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix
```

5.  Provide screenshot of _auto shutdown configuration_ for `LS_XX`. Is there any command to show this? What is the time-zone? What should be the correct time settings considering the time zone differences?

[Autoshutdown config  screenshot](https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/CheckPoint6/images/LS81-autoshutdown%20config.png)

<img src="images/LS81-autoshutdown config.png"
title="LS81-autoshutdown config.png"
 style="float: left; margin-right: 10px;" /> 




-----
Answer to question:

```
Command that can be used:
 az vm show --name LS-81  -g Student-RG-954521 --query autoShutdown 

 timezone used is 5:00 AM UTC (Coordinated Universal Time)
 if  we need to consider eastern time as the set time zone then the time shouldl be set to 12:00 AM Eastern time.  

```
</details>

🫡 The End 