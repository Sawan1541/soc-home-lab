\## What is Wazuh, and why deploy it?

Wazuh is a SIEM. It makes it easy to consolidate logs and alerts in one place, which is useful for the defender (ubuntu-target) to find out how and when attacks are happening.



SIEM (security information and event management): collects logs from many machines and stores them.

Also able to flag things that need attention

Agent: Small piece of software installed whose job is to just read logs and send to Wazuh

Event: Single piece of data forwarded to Wazuh by agent

Rule: Like a signature (pattern that Wazuh checks for)

Alert: Gets generated when event matches a rule



\---



\## Architecture decision

Hosting Wazuh on a separate VM from ubuntu-target because we don’t want monitoring and the target on the same machine. This makes it possible for attackers to manipulate the monitoring system if they gain access to the target.



\---



\## Installation

Wazuh install scripts:



wazuh-manager@wazuh-manager:\~$ sudo bash wazuh-install.sh -a

This script installed an indexer, manager, filebeat, and dashboard.



swan@ubuntu-target:\~$ wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent\_4.12.0-1\_amd64.deb \&\& sudo WAZUH\_MANAGER='192.168.56.103' WAZUH\_AGENT\_NAME='ubuntu-target' dpkg -i ./wazuh-agent\_4.12.0-1\_amd64.deb

swan@ubuntu-target:\~$ sudo systemctl daemon-reload

swan@ubuntu-target:\~$ sudo systemctl enable wazuh-agent

swan@ubuntu-target:\~$ sudo systemctl start wazuh-agent



These scripts installed the agent that maintains the connection to Wazuh-Manager (the VM that the dashboard is hosted on), a log collector, a FIM (file integrity monitoring) system, and two daemons that handle background modules and automated responses. 



\---



\## Troubleshooting: indexer startup timeout

When running the initial Wazuh install script (sudo bash wazuh-install.sh -a), I initially ran into an error. Checked logs (tail), which revealed a startup timeout:



"Consumed 3min 1.302s CPU time over 3min 303ms wall clock time"



I then overrode the timeout with a .conf file, which led to a clean reinstall. Also ran "sysctl vm.max\_map\_count" in case there was a memory issue, but that wasn't the case.



\---



\## Agent deployment

Deployed an agent on ubuntu-target through the Wazuh dashboard, where I used the server's (target's) host-IP address to get the correct install script. Ran install scripts to deploy ubuntu-target's agent. (more on this in ##Installation)



\---



\## Verification

Tested Wazuh dashboard and the deployed agent on ubuntu-target with a successful ssh login into ubuntu-target. The ssh attempt/success showed on the SIEM dashboard, which completed a verification that the agent is working correctly.

The logs on Wazuh were different from logs in journalctl output--Wazuh is able to parse output and give information such as extracting source IPs into fields, mapping to MITRE ATT\&CK tactics, etc.

