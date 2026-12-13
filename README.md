# nmap-Notes-From-THM

| **Scan Type**          | **Example Command**                       | **Probe Sent**                         | **Host Is Up If It Returns** |
| :--------------------- | :---------------------------------------- | :------------------------------------- | :--------------------------- |
| ARP Scan               | sudo nmap -PR -sn 10.200.6.0/24           | ARP request (same subnet only)         | ARP reply                    |
| ICMP Echo Scan         | sudo nmap -PE -sn 10.200.6.0/24           | ICMP Type 8 (Echo)                     | ICMP Type 0 (Echo Reply)     |
| ICMP Timestamp Scan    | sudo nmap -PP -sn 10.200.6.0/24           | ICMP Type 13                           | ICMP Type 14                 |
| ICMP Address Mask Scan | sudo nmap -PM -sn 10.200.6.0/24           | ICMP Type 17                           | ICMP Type 18                 |
| TCP SYN Ping Scan      | sudo nmap -PS22,80,443 -sn 10.200.6.0/30  | TCP SYN                                | SYN/ACK or RST               |
| TCP ACK Ping Scan      | sudo nmap -PA22,80,443 -sn 10.200.6.0/30  | TCP ACK                                | RST                          |
| UDP Ping Scan          | sudo nmap -PU53,161,162 -sn 10.200.6.0/30 | UDP datagram, ideally to a closed port | ICMP port unreachable        |

---

| **Option** | **Purpose**                             |
| :--------- | :-------------------------------------- |
| -n         | no DNS lookup                           |
| -R         | reverse-DNS lookup for all hosts        |
| -sn        | host discovery only (no port scaning)   |
