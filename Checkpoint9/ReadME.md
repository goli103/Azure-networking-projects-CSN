
# Checkpoint9 Submission


| **Information**        |                              |
| :-----------           | :-----------                  |
|**COURSE INFORMATION** | **_CSN400NAA_**              |
| **STUDENT’S NAME**  | **_Golnaz|
 |



### Table of Contents

1. [Part A - Logging and Analyzing DNS and HTTP Traffic](#part-a---logging-and-analyzing-dns-and-http-traffic)
2. [Part B - Logging and Analyzing FTP and MySQL Traffic](#part-b---logging-and-analyzing-ftp-and-mysql-traffic)
3. [Part C - Adjusting firewalls to DROP and LOG Traffic](#part-c---adjusting-firewalls-to-drop-and-log-traffic)
4. [Part D - Azure Cost Analysis Charts](#part-d---azure-cost-analysis-charts)

--------



### **Part A - Logging and Analyzing DNS and HTTP Traffic**
iis-apachepcap.png


 <img src="Images/iis-apachepcap.png" alt="iis-apachepcap.png" style="float: left; margin-right: 10px;" /> |


-------

### **Part B - Logging and Analyzing FTP and MySQL Traffic**

ftp-mysql-pcap.png

 <img src="Images/ftp-mysql-pcap.png" alt="ftp-mysql-pcap.png" style="float: left; margin-right: 10px;" /> |




-------


### **Part C - Adjusting firewalls to DROP and LOG Traffic**

lr-nondrop-log-filtered.pcap.png

 <img src="Images/lr-nondrop-log-filtered.pcap.png" alt="lr-nondrop-log-filtered.pcap.png" style="float: left; margin-right: 10px;" /> |


```
update to drop and log 

echo "-------------------------------------------"
echo "FTP Administration Port"
echo "allow any tcp traffic pass through Source WC-81 subnet to Destination LR-81 for destination FTP protocol"
# Log and drop FTP traffic to WS-81 on the control port
iptables -A FORWARD -p tcp -d 172.17.81.36 --dport 21 -j LOG --log-prefix "TO_DROP_FTP"
iptables -A FORWARD -p tcp -d 172.17.81.36 --dport 21 -j DROP



 Allow forwarding SSH traffic on port 22 from Windows Client to Server SN1
echo "-------------------------------------------"
echo "SSH"
echo "Allow forwarding all SSH traffic on port 22 from any source to any destination"
iptables -A FORWARD -p tcp -s 10.27.81.0/24 -d 172.17.81.32/27 --dport 22 -j ACCEPT
# Log and drop SSH session traffic from LS-81
iptables -A FORWARD -p tcp -s 172.17.81.32/27 --sport 22 -j LOG --log-prefix "TO_DROP_SSH"
iptables -A FORWARD -p tcp -s 172.17.81.37 --sport 22 -j DROP

 ``````

4.
```
tcpdump command 

sudo tcpdump -i any -qnns 0 -w  apache-iis.pcap

```

log for drop traffic : lr-drop-log-filtered.log



```

command sudo tail -100 /var/log/messages | grep -i "10.27.81.4" | grep -i "172.17.81.37"

Jul 28 19:43:13 LR-81 kernel: TO_DROP_SSHIN=eth0 OUT=eth0 MAC=60:45:bd:cd:6b:57:ac:3d:94:1c:08:54:08:00 SRC=172.17.81.37 DST=10.27.81.4 LEN=52 TOS=0x00 PREC=0x00 TTL=63 ID=0 DF PROTO=TCP SPT=22 DPT=53636 WINDOW=29200 RES=0x00 ACK SYN URGP=0 

Jul 28 19:45:58 LR-81 kernel: TO_DROP_FTPIN=eth0 OUT=eth0 MAC=60:45:bd:cd:6b:57:ac:3d:94:1c:08:54:08:00 SRC=10.27.81.4 DST=172.17.81.36 LEN=52 TOS=0x00 PREC=0x00 TTL=127 ID=61545 DF PROTO=TCP SPT=53660 DPT=21 WINDOW=64240 RES=0x00 SYN URGP=0 

```



-------

### **Part D - Azure Cost Analysis Charts**



| No. | Scope | Chart Type | VIEW Type |  Date Range | Group By | Granularity| ScreenShot |
|-|-|-|-|-|-|-|-|
|1|Student-RG-954521| Column (Stacked) | DailyCosts | Last 7 Days | Resource | Daily | <img src="Images/daily-cost-barchart.png" alt="Daily Cost Barchart" style="float: left; margin-right: 10px;" /> |
|2|Student-RG-954521| Column (Stacked) | DailyCosts | Last 7 Days | Service | Daily | <img src="Images/daily-cost-service-barchart.png" alt="Daily Cost Service-Barchart.png" style="float: left; margin-right: 10px;" /> |
|3|Student-RG-954521| Area| AccumulatedCosts | Last 7 Days | Resource | Accumulated | <img src="Images/accumulated-resource-barchart.png" alt="Accumulated Resource Barchart" style="float: left; margin-right: 10px;" /> |
|4|Student-RG-954521| Pie Chart | NA | Last Month | Service Name | NA | <img src="Images/service-name-piechart.png" alt="Service Name Piechart" style="float: left; margin-right: 10px;" /> |
|5|Student-RG-954521| Pie Chart | NA | Last Month | Service Family | NA | <img src="Images/service-family-piechart.png" alt="Service Family Piechart" style="float: left; margin-right: 10px;" /> |
|6|Student-RG-954521| Pie Chart | NA | Last Month | Product | NA | <img src="Images/product-piechart.png" alt="Product Piechart" style="float: left; margin-right: 10px;" /> |



