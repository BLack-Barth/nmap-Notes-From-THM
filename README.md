# nmap-Notes-From-THM

You have learned how ARP, ICMP, TCP, and UDP can detect live hosts by completing this room. Any response from a host indicates that it is online. Below is a quick summary of the Nmap command-line options we covered.

Scan Type	Example Command	Probe Sent	Host Is Up If It Returns
ARP Scan	sudo nmap -PR -sn 10.200.6.0/24	ARP request (same subnet only)	ARP reply
ICMP Echo Scan	sudo nmap -PE -sn 10.200.6.0/24	ICMP Type 8 (Echo)	ICMP Type 0 (Echo Reply)
ICMP Timestamp Scan	sudo nmap -PP -sn 10.200.6.0/24	ICMP Type 13	ICMP Type 14
ICMP Address Mask Scan	sudo nmap -PM -sn 10.200.6.0/24	ICMP Type 17	ICMP Type 18
TCP SYN Ping Scan	sudo nmap -PS22,80,443 -sn 10.200.6.0/30	TCP SYN	SYN/ACK or RST
TCP ACK Ping Scan	sudo nmap -PA22,80,443 -sn 10.200.6.0/30	TCP ACK	RST
UDP Ping Scan	sudo nmap -PU53,161,162 -sn 10.200.6.0/30	UDP datagram, ideally to a closed port	ICMP port unreachable
Remember to add -sn if you are only interested in host discovery without port-scanning. Omitting -sn will let Nmap default to scanning live hosts for ports.

Option	Purpose
-n	no DNS lookup
-R	reverse-DNS lookup for all hosts
-sn	host discovery only
Effective live host discovery with Nmap lays the foundation for any successful penetration test. Knowing which hosts are online ensures accurate scoping and efficient follow-up scans. Stay tuned for more hands-on recon and enumeration insights.

Answer the questions below
Ensure you have noted all the Nmap options explained in this room. To continue learning about Nmap, please join the room Nmap Basic Port Scans, which introduces the basic types of port scans.
