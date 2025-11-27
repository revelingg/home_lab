

 ## Platform 
	 VirtualBox V.7


##  Summary
	During this lab, I created and populated a small homelab consisting of 1 windows server to be the domain controller, a windows 10 device to server as the end user device and then a kali machine to serve as the attacker for future pentesting. After all devices had been created and the network was setup with private Class C ip addresses (172.16.0.100-200), DHCP, RAS, and NAT were configured on the domain controller, along with the domain being populated via powershell scripting with around 1k users, and put in their respective OU's. Lastly, a seperate admin account was created, and the windows host was added to the domain, fully setting up the network 
## Devices Created 
	1: Domain Controller ( Windows Server 2022)
		- confiured with 4 CPUS/4GB RAM
		- NAT adapter for external connectivity to the Internet 
		- Second adapter served as the internal connection to VirtualBox & other devices on the network via DHCP
	2. Windows 10 Client
		-  confiured with 4 CPUS/4GB RAM
		- Connects to the internal network via DHCP recieved from the domain controller 
		- Connected to the domian
	3. Kali Attacker:
		- Uses the NAT to connect to the internet, but on the second adapter connects to the windows internal network 
		- Can reach anything externally and within the 172.16.0.x network

## DHCP Scope
	The Scope for this project is as follows
		- Network: 172.16.0.0/24
		- Range: 172.16.0.100-200
		- DNS: 172.16.0.1 (Also serves as the IP address for the domain controller & default gateway being 127.0.0.1 for the DC)


## Network Diagram attached 