# Introduction
The goal of this project is to build a medium-sized enterprise from scratch. This project is being completed by Emma Sullivan and Lily Nelsen. 

***
# Project Milestones
* [[Milestone 1]]
* [[Milestone 2]]
* [[Milestone 3]]

***
# VMS
| System        | IP           | Description                                       | Notes                |
| ------------- | ------------ | ------------------------------------------------- | -------------------- |
| FW1-TheGays   | 172.16.1.2   | PFSense Firewall between SYS265-WAN and GROUP-LAN | [[Firewall Config]]  |
| Docker        |              | Ubuntu                                            | (Not configured yet) |
| DHCP1         |              | RockyOS                                           | (Not configured yet) |
| DHCP2         |              | RockyOS                                           | (Not configured yet) |
| DC1-TheGays   | 172.16.1.12  | Server 2019 Core                                  | [High Availability Domain Controller](https://github.com/sullivaneg/SYS265_Final-Project/wiki/Configuring-a-High-Availability-Domain-Controller) |
| DC2-TheGays   | 172.16.1.13  | Server 2019 Core                                  | [High Availability Domain Controller](https://github.com/sullivaneg/SYS265_Final-Project/wiki/Configuring-a-High-Availability-Domain-Controller) |
| MGMT1-TheGays | 172.16.1.14  | Server 2019 GUI                                   | [High Availability Domain Controller](https://github.com/sullivaneg/SYS265_Final-Project/wiki/Configuring-a-High-Availability-Domain-Controller) |
| WKS1-TheGays  | 172.16.1.100 | Windows 10                                        | [[Workstation Config]] |
| WKS2-TheGays  | 172.16.1.101 | Windows 10                                        | [Workstation Config](https://github.com/sullivaneg/SYS265_Final-Project/wiki/Workstation-Config)                     |
| MGMT2         |              | Ubuntu                                            | (Not configured yet) |
| DFS1          |              | Server 2019 Core                                  | (Not configured yet) |
| DFS2          |              | Server 2019 Core                                  | (Not configured yet) |
| Util          |              | RockyOS                                           | (Not configured yet) |
