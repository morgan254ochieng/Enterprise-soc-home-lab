Objective
To scan the AD and find out the open ports,services,version and potential vulnerability 
Tools 
Nmap
Kali-Linux 
 commands runed 
sudo nmap -sS -sV -ip <ranges> <AD-ip>
 I used the -sS to ensure it is stealth 
Then used the -sV for nmap to discover the version of services running behind the ports 
*The outputs we be shown in screenshots *
Lesson learned 
Since the ports kept filtering the packets i shifted and decide to use ranges instead of full port scan which yield result 
-Some of the interesting ports i  found were 445-for smb running microsoft-ds ,636 ldapssl,464-kpasswd,135-msrpc,139-netbios-ssn,53-domain,88-kerberos-se