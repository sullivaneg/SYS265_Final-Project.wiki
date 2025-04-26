# Introduction
The goal of this project is to build a medium-sized enterprise from scratch. This project is being completed by Emma Sullivan and Lily Nelsen. 

***
# Project Milestones
* [[Milestone 1]]
* [[Milestone 2]]
* [[Milestone 3]]
***

#  Requirements Verification Traceability Matrix (RVTM)
[1. Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.
2. DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.
3. MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.
4. Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook.
5. MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems.
6. Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).
7. Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)
8. Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.
9. Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.
10. Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.
11. Use Ansible to install an apt-package.
12. Use Ansible to install a yum package.
13. Use Ansible to add a new Linux local user can be an SSH user or one with a password.
14. Use Ansible to add a new Windows domain user.     
](https://wiki.crowncloud.net/?How_to_Install_MediaWiki_on_Rockylinux_9)

***
# VMS
| System        | IP           | Description                                       | Notes                |
| ------------- | ------------ | ------------------------------------------------- | -------------------- |
| FW1-TheGays   | 172.16.1.2   | PFSense Firewall between SYS265-WAN and GROUP-LAN | [[Firewall Configuration]]  |
| Docker        | 172.16.1.5   | Ubuntu                                            | [[Docker Configuration]] |
| DHCP1-TheGays | 172.16.1.10  | RockyOS                                           | [[Configuring Redundant DHCP]] |
| DHCP2-TheGays | 172.16.1.11  | RockyOS                                           | [[Configuring Redundant DHCP]] |
| DC1-TheGays   | 172.16.1.12  | Server 2019 Core                                  | [High Availability Domain Controller](https://github.com/sullivaneg/SYS265_Final-Project/wiki/Configuring-a-High-Availability-Domain-Controller) |
| DC2-TheGays   | 172.16.1.13  | Server 2019 Core                                  | [High Availability Domain Controller](https://github.com/sullivaneg/SYS265_Final-Project/wiki/Configuring-a-High-Availability-Domain-Controller) |
| MGMT1-TheGays | 172.16.1.14  | Server 2019 GUI                                   | [High Availability Domain Controller](https://github.com/sullivaneg/SYS265_Final-Project/wiki/Configuring-a-High-Availability-Domain-Controller) |
| WKS1-TheGays  | 172.16.1.125 (DHCP) | Windows 10                                        | [[Configuring and Domain Joining WKS1 and WKS2]] |
| WKS2-TheGays  | 172.16.1.101 | Windows 10                                        | [[Configuring and Domain Joining WKS1 and WKS2]] |
| MGMT2         | 172.16.1.16  | Ubuntu                                            | [[Linux Management Box Configuration]] |
| DFS1          | 172.16.1.17  | Server 2019 Core                                  | [[DFS Server Configuration]] |
| DFS2          | 172.16.1.18  | Server 2019 Core                                  | [[DFS Server Configuration]] |
| Util          | 172.16.1.15  | RockyOS                                           | [[Rocky Linux Util Box Configuration]] |
