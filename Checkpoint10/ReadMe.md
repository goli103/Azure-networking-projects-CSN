# Checkpoint10 Submission


| **Information**        |                              |
| :-----------           | :-----------                  |
|**COURSE INFORMATION** | **_CSN400NAA_**              |
| **STUDENT’S NAME**  | **_Golnaz** |
 



### Table of Contents

1. [Part A – Route Table Updates](#part-a---route-table-updates)
2. [Part B – Port Forwarding Basic Connectivity](#part-b--–port-forwarding-basic-connectivity)
3. [Part C – Logging and Isolating Masqueraded Packets](#part-c-logging-and-isolating-masqueraded-packets)
4. [Part D - Azure Cost Analysis Charts](#part-d---azure-cost-analysis-charts)


---------------------------------------
### Part A – Route Table Updates

 - #### Route table commands 

```
az network route-table list -g Student-RG-954521 --output table
DisableBgpRoutePropagation    Location    Name      ProvisioningState    ResourceGroup      ResourceGuid
----------------------------  ----------  --------  -------------------  -----------------  ------------------------------------
False                         canadaeast  RT-81     Succeeded            Student-RG-954521  8762363c-b312-4c1d-ab03-fa853aab1f8a
False                         canadaeast  RT-EX-81  Succeeded            Student-RG-954521  80140e8f-5d8c-42f5-8f80-eef713f8a423



----------------------------------------------------------
az network route-table route list --route-table-name RT-81 -g Student-RG-954521 --out table
AddressPrefix     HasBgpOverride    Name              NextHopIpAddress    NextHopType       ProvisioningState    ResourceGroup
----------------  ----------------  ----------------  ------------------  ----------------  -------------------  -----------------
172.17.81.32/27   False             Route-to-Server   192.168.81.36       VirtualAppliance  Succeeded   Student-RG-954521
10.27.81.0/24     False             Route-to-Desktop  192.168.81.36       VirtualAppliance  Succeeded   Student-RG-954521
192.168.49.32/27  False             External-Router   192.168.81.36       VirtualAppliance  Succeeded   Student-RG-954521

-------------------------------------------------------




az network route-table route list --route-table-name RT-EX-81 -g Student-RG-954521 --out table
AddressPrefix     HasBgpOverride    Name          NextHopIpAddress    NextHopType       ProvisioningState    ResourceGroup
----------------  ----------------  ------------  ------------------  ----------------  -------------------  -----------------
192.168.49.32/27  False             Route-to-Hub  192.168.99.36       VirtualAppliance  Succeeded    Student-RG-954521

------------------------------------------------------------






```






-------------

### Part B – Port Forwarding Basic Connectivity


- #### nat_basic-connectivity.sh
- [nat_basic-connectivity.sh](https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/Checkpoint10/files/Nat-basic-connectivitysh.txt)

- #### firewalls-cp10.sh

- [firewalls-cp10.sh](https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/Checkpoint10/files/firewalls-cp10.sh.txt)



--------

### Part C – Logging and Isolating Masqueraded Packets

- [masqueraded-logged.log](https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/Checkpoint10/files/masqueraded-logged.log.txt)

- #### masqueraded-logged.log

<details><summary>log preview</summary> 

```
Aug  1 18:02:52 LR-81 kernel: TO_LOG-captures-masqueradingIN=eth0 OUT=eth0 MAC=60:45:bd:cd:6b:57:d4:af:f7:fd:4e:3c:08:00 SRC=192.168.49.36 DST=172.17.81.36 LEN=40 TOS=0x00 PREC=0x00 TTL=125 ID=27112 DF PROTO=TCP SPT=54001 DPT=80 WINDOW=2050 RES=0x00 ACK URGP=0 


Aug  1 18:02:58 LR-81 kernel: TO_LOG-captures-masqueradingIN=eth0 OUT=eth0 MAC=60:45:bd:cd:6b:57:d4:af:f7:fd:4e:3c:08:00 SRC=192.168.49.36 DST=172.17.81.37 LEN=52 TOS=0x00 PREC=0x00 TTL=125 ID=27115 DF PROTO=TCP SPT=54003 DPT=80 WINDOW=64240 RES=0x00 SYN URGP=0 

Aug  1 18:04:59 LR-81 kernel: TO_LOG-captures-masqueradingIN=eth0 OUT=eth0 MAC=60:45:bd:cd:6b:57:d4:af:f7:fd:4e:3c:08:00 SRC=192.168.49.36 DST=172.17.81.37 LEN=52 TOS=0x00 PREC=0x00 TTL=125 ID=27615 DF PROTO=TCP SPT=54024 DPT=3306 WINDOW=64240 RES=0x00 SYN URGP=0 

Aug  1 18:13:19 LR-81 kernel: TO_LOG-captures-masqueradingIN=eth0 OUT=eth0 MAC=60:45:bd:cd:6b:57:d4:af:f7:fd:4e:3c:08:00 SRC=192.168.49.36 DST=172.17.81.36 LEN=52 TOS=0x00 PREC=0x00 TTL=125 ID=27640 DF PROTO=TCP SPT=54077 DPT=3389 WINDOW=64240 RES=0x00 SYN URGP=0

Aug  1 18:14:46 LR-81 kernel: TO_LOG-captures-masqueradingIN=eth0 OUT=eth0 MAC=60:45:bd:cd:6b:57:d4:af:f7:fd:4e:3c:08:00 SRC=192.168.49.36 DST=172.17.81.37 LEN=52 TOS=0x00 PREC=0x00 TTL=125 ID=28078 DF PROTO=TCP SPT=54087 DPT=22 WINDOW=64240 RES=0x00 SYN URGP=0 


```

</details>

- #### masqueraded-capture.pcap

- [masqueraded-capture.pcap](https://github.com/173480211-myseneca/CSN400-Capstone/blob/main/Checkpoint10/files/masqueraded-capture.pcap)

 - #### masqueraded-capture.pcap screenshot 

<img src="Images/masqueraded-capture.png"
     alt="masqueraded-capture"
     style="float: center; margin-right: 10px;"/>





----------

### Part D - Azure Cost Analysis Charts

| No. | Scope | Chart Type | VIEW Type |  Date Range | Group By | Granularity| ScreenShot |
|-|-|-|-|-|-|-|-|
|1|Student-RG-954521| Column (Stacked) | DailyCosts | Last 7 Days | Resource | Daily | <img src="Images/daily-cost-barchart.png" alt="Daily Cost Barchart" style="float: left; margin-right: 10px;" /> |
|2|Student-RG-954521| Column (Stacked) | DailyCosts | Last 7 Days | Service | Daily | <img src="Images/daily-cost-service-barchart.png" alt="Daily Cost Service-Barchart.png" style="float: left; margin-right: 10px;" /> |
|3|Student-RG-954521| Area| AccumulatedCosts | Last 7 Days | Resource | Accumulated | <img src="Images/accumulated-resource-barchart.png" alt="Accumulated Resource Barchart" style="float: left; margin-right: 10px;" /> |
|4|Student-RG-954521| Pie Chart | NA | Last Month | Service Name | NA | <img src="Images/service-name-piechart.png" alt="Service Name Piechart" style="float: left; margin-right: 10px;" /> |
|5|Student-RG-954521| Pie Chart | NA | Last Month | Service Family | NA | <img src="Images/service-family-piechart.png" alt="Service Family Piechart" style="float: left; margin-right: 10px;" /> |
|6|Student-RG-954521| Pie Chart | NA | Last Month | Product | NA | <img src="Images/product-piechart.png" alt="Product Piechart" style="float: left; margin-right: 10px;" /> |


- #### Dashboard image 

<img src="Images/dashboard.png"
     alt="Dashboard"
     style="float: center; margin-right: 10px;"/>






----------

