**# Attack Scenario 1: Network Reconnaissance**





**## Objective**

With Ubuntu-Target and Kali Linux set up, my objective here was to do recon from Kali to "gather information" about the target (Ubuntu-Target). From the defender's perspective, the objective here was to try and find out what scans/recon was being done from Kali.



\---



**## Actions**

Attacker (from Kali):

&#x09;1. Ran "nmap 192.168.56.101" against Ubuntu-Target's default 1000 ports.

&#x09;2. Ran "nmap -sV 192.168.56.101" to do the same but also get OS/Linux version info.

Defender (from ssh to Ubuntu-Target)

&#x09;1. Ran "sudo tcpdump -i enp0s8 not port 22" to show tcpdump from the nmap scan.



\---



**## Evidence (Attacker)**

┌──(kali㉿kali)-\[\~]

└─$ nmap 192.168.56.101

Starting Nmap 7.99 ( https://nmap.org ) at 2026-09-14 11:40 -0400

Nmap scan report for 192.168.56.101

Host is up (0.00065s latency).

Not shown: 999 closed tcp ports (reset)

PORT   STATE SERVICE

22/tcp open  ssh

MAC Address: 08:00:27:60:AA:01 (Oracle VirtualBox virtual NIC)



Nmap done: 1 IP address (1 host up) scanned in 2.19 seconds



┌──(kali㉿kali)-\[\~]

└─$ nmap -sV 192.168.56.101

Starting Nmap 7.99 ( https://nmap.org ) at 2026-09-13 19:02 -0400

Nmap scan report for 192.168.56.101

Host is up (0.00030s latency).

Not shown: 999 closed tcp ports (reset)

PORT   STATE SERVICE VERSION

22/tcp open  ssh     OpenSSH 10.2p1 Ubuntu 2ubuntu3.5 (Ubuntu Linux; protocol 2.0)

MAC Address: 08:00:27:60:AA:01 (Oracle VirtualBox virtual NIC)

Service Info: OS: Linux; CPE: cpe:/o:linux:linux\_kernel



Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .

Nmap done: 1 IP address (1 host up) scanned in 4.97 seconds



\---



**## Evidence (Defender)**

swan@ubuntu-target:\~$ sudo tcpdump -i enp0s8 not port 22

tcpdump: verbose output suppressed, use -v\[v]... for full protocol decode

listening on enp0s8, link-type EN10MB (Ethernet), snapshot length 262144 bytes

23:46:18.493766 ARP, Request who-has ubuntu-target tell 192.168.56.102, length 46

23:46:18.493806 ARP, Reply ubuntu-target is-at 08:00:27:60:aa:01 (oui Unknown), length 28

23:46:20.554414 ARP, Request who-has ubuntu-target tell 192.168.56.102, length 46

23:46:20.554437 ARP, Reply ubuntu-target is-at 08:00:27:60:aa:01 (oui Unknown), length 28

23:46:20.555593 IP 192.168.56.102.34370 > ubuntu-target.smtp: Flags \[S], seq 115368222, win 1024, options \[mss 1460], length 0

23:46:20.555594 IP 192.168.56.102.34370 > ubuntu-target.domain: Flags \[S], seq 115368222, win 1024, options \[mss 1460], length 0

etc.. for all ports.



\---



**## Analysis**

Nmap was able to correctly identify the Linux OS and OpenSSH software version (OpenSSH 10.2p1 Ubuntu 2ubuntu3.5) version on Ubuntu-Target.



Tcpdump was able to provide the defender with information about the source IP 192.168.56.102 with source port 34370, which stays the same for every port scan. Since all SYN packets originated from the same IP, it's obvious this was an automated port scan instead of a human manually performing these checks. This is an early indicator of a potential attack. The output also shows that the target was indeed ubuntu-target.



\---



**## MITRE ATT\&CK Mapping**

Tactic: Discovery

Technique ID: T1046



This discovery tactic shows an attacker trying to understand the environment before deciding what to target. This attack type fits perfectly into network reconnaisance/discovery because it lets the attacker (Kali) use port, vulnerability, and/or wordlist scans to get information about a target. In this particular case, I used port scans with nmap.



\---



**## Defender Visibility**

Ubuntu-Target's authentication logs do not show nmap scans because of how low-level the scan actually is. SYN packets aren't visible unless the defender runs tcpdump (or some low-level log) during the attacker's recon. A fix for this will be done later in the project.

