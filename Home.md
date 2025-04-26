# Introduction
The goal of this project is to build a medium-sized enterprise from scratch. This project is being completed by Emma Sullivan and Lily Nelsen. 

***
# Project Milestones
* [[Milestone 1]]
* [[Milestone 2]]
* [[Milestone 3]]
***

#  Requirements Verification Traceability Matrix (RVTM)
To see RVTM documentation go to [[RVTM]]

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
