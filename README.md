# Cybersecurity-Network-Defence-and-Risk-Management
A personal home lab where I built and secured my own virtual network, with an OPNsense firewall, an Ubuntu server and a Kali Linux client. I set up firewall rules, a login portal, intrusion detection with Suricata and malware scanning with ClamAV, then tested every control and documented the results.

Prerequisites
Overview

This project is a small virtual network that I am building to practise network defence. An OPNsense firewall sits between a client network and a server network, so all traffic between them has to pass through the firewall.

In this lab I will:

write firewall rules that allow only the services users need
require users to log in through a captive portal
detect scans and web attacks with Suricata
detect and quarantine a test file with ClamAV
test each control and record the evidence

The scenario is based on a university network defence exercise. I am rebuilding the lab on my own to practise the full process and document it.

Why the lab is fully virtual

I first looked at placing OPNsense in front of my home network. That needs a machine with two wired network connections, and my laptops have no Ethernet ports. I chose to run the whole lab in VirtualBox on one laptop instead.

Benefit: my home router and other devices are not changed.
Limitation: OPNsense sees only traffic from the lab VMs, not from other devices in my home.
Network design
WAN: DHCP
SERVER_NET 192.168.10.1/24
CLIENT_NET 192.168.20.1/24
Internet via laptop Wi-Fi
VirtualBox NAT
OPNsense firewall
Ubuntu Server 192.168.10.10
Kali client 192.168.20.10
VM	Role	IP address	Gateway and DNS	VirtualBox adapters
OPNsense	Firewall and router	WAN: DHCP
SERVER_NET: 192.168.10.1/24
CLIENT_NET: 192.168.20.1/24	WAN: from DHCP	1: NAT
2: Internal Network cfbs-server
3: Internal Network cfbs-client
Ubuntu Server	Web, SSH, database and FTP server	192.168.10.10/24	192.168.10.1	1: Internal Network cfbs-server
Kali Linux	Staff client and testing machine	192.168.20.10/24	192.168.20.1	1: Internal Network cfbs-client

192.168.20.50 is the admin address. It is not a fourth VM. I will temporarily change the Kali IP to .50 to test admin access, then back to .10 to test staff access.

Ubuntu Server and Kali each have only one adapter, so they cannot bypass the firewall.

Host laptop
Item	Value
RAM	8 GB DDR4
CPU	10 cores
Free disk space	385 GB of 475 GB
Hardware virtualization	Enabled
VM resources

With 8 GB of RAM in total, memory is the main limit. I will install the VMs one at a time with more memory, then lower it before running all three together.

VM	RAM during install	RAM with all VMs running	CPU cores	Virtual disk
OPNsense	3 GB	2 GB	2	16 GB
Ubuntu Server (no desktop)	2 GB	1 GB	1	25 GB
Kali Linux	2 GB	2 GB	2	Size set by the prebuilt image

Known risk: the OPNsense documentation lists 3 GB as the minimum for a virtual machine, so 2 GB is below the documented minimum. If OPNsense becomes unstable, especially with Suricata running, I will raise it to 3 GB and shut down any VM that a test does not need.
