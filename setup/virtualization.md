Chose VirtualBox as the virtualization software because it's free

and beginner friendly for my first project.



The four networking modes are NAT, bridged, host-only, and internal.

1.) NAT --> For reaching the internet through my computer.

2.) Bridged --> Makes the VM appear as a device on my real home network,

&#x09;	which we avoid because that means Kali's attack traffic

&#x09;	would be on my real Wi-Fi.

3.) Host-only --> This is a connection between the host computer (my windows laptop)

&#x09;	  and the VMs or the VMs talking to each other, but doesn't

&#x09;	  provide internet access.

4.) Internal --> This is for the VMs communicating with each other, and doesn't

&#x09;	 let my host computer talk to them.



For this lab, I used NAT and Host-only. NAT gives internet access, which

is useful in many scenarios, and Host-only, because the VMs need to be able

to communicate with my host computer.



192.168.56.101/24 is the subnet being used for the lab network. The /24 means

the first 24 bits of the IP always stay the same, but everything after that

(.101) can change.



Keeping the lab traffic off my real home network is essential to prevent

any of the scans and attacks off any real devices that I don't intend to attack.

