\## What is Suricata, and why deploy it?

Suricata is a network IDS (intrusion detection system), which watches packets and compares them against rules (using the Emerging Threats Open rules). I deployed Suricata because it can inspect the actual packets, giving it the ability to see things that a SIEM like Wazuh can't. The two complement each other by focusing on different things (Wazuh watches logs, Suricata inspects packets).



\---



\## Sensor placement

I installed Suricata on Ubuntu-Target so it could see all the traffic that's on the target's interface (enp0s8). However, this means the sensor can't see anything going between Kali and Wazuh, since it only listens on Ubuntu-Target. One tradeoff here is that if Ubuntu-Target was compromised, the sensor could be tampered with.



\---



\## Installation and troubleshooting

During installation, I faced a few problems. First, the VMs had the wrong clock because saving their state saved the clock as well, which meant their clocks still showed a previous date. This led to installation of Suricata failing because the VM's clock was 91 days behind, and apt rejected Ubuntu repository files ("invalid for another 91d 8h"). To fix this, I ran "sudo chronyc makestep", which was needed because chrony corrects its clock extremely slowly and would've taken a long time to make this fix by itself. To prevent this from now on, I will shut down the VMs instead of saving their states each time.



Also, Suricata was using a default interface (eth0), instead of Ubuntu-Target's (enp0s8). This had to be changed manually so that Suricata could listen on the correct interface.



The last installation troubleshooting was due to missing rules in Suricata's installation. Installing the sensor means nothing if it has no rules to compare packets to, so I had to download the rules by running "sudo suricata-update", where it downloaded the Emerging Threats Open ruleset (69,611 loaded, 53,634 enabled).



\---



\## Verification

After installing, I started Suricata on Ubuntu-Target, and verified that it was working. I did this by checking that the engine started on enp0s8, and tested pinging and running an nmap scan from Kali Linux. Both increased Suricata's packet counters (with the nmap scan taking it from 6242 to 8441 packets and the ICMP-only counter going from 18 to 28 for 5 requests/5 replies on the ping), meaning Suricata saw both tests. Also, Kali's hostname was in a DHCP packet, and Suricata caught this and alerted me (this wasn't a test, it just happened to do this).



\---



\## Findings: visibility vs. detection

As I mentioned above, Suricata saw the ping and nmap scan from Kali Linux. However, it didn't alert for either. This is likely because the Emerging Threats Open rules weren't triggered by either of these scenarios, which is why a custom rule setup is something I will be setting up in Phase 10 of this project.



Auth.log saw nothing for the nmap scan and ICMP has no application to log it (for the ping), so Wazuh would have nothing to report for either, and Suricata saw the traffic but didn't alert.

