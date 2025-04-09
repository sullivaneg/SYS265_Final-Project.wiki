# Overview
We have three boxes involved in creating the high availability domain controller. We have DC1 and DC2, two Windows Server Core boxes that will be our two domain controllers. And we have mgmt1, which is our windows management box. The goal of this step is to utilize two domain controllers in order to create redundancy and availability within a domain in the event that one of the controllers is down. If one of the domain controllers were down, the goal is that the domain would still be usable and rely on the other domain controller until both were up and running again (Evans, et al. (My final project for SYS 255)).

***
# Setting up DC1
## Step 1: Cabling
DC1 should be connected to the LAN. 
## Step 2: Sconfig
* IP: 172.16.1.12
* Netmask: 255.255.255.0
* Gateway: 172.16.1.2
* Preferred DNS: 172.16.1.13
* Alternate DNS: 127.0.0.1
* Computer Name: DC1-TheGays
##Step 3: Installing AD DS
DC1 is a server 2019 core so this role is added using Powershell. First, exit sconfig to the command line and type "Powershell". In Powershell:    

'''    
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools     
'''    
    
Next we want to install the forest:    
'''    
Install-ADDSForest -DomainName TheGays.local    
'''    

![image](https://github.com/user-attachments/assets/1f1f42e5-2816-48ae-8088-b799d65020f6)

***
# Setting up MGMT1
## Step 1: Cabling
MGMT1 should be connected to the LAN. 
## Step 2: Sconfig
* IP: 172.16.1.14
* Netmask: 255.255.255.0
* Gateway: 172.16.1.2
* Preferred DNS: 172.16.1.12
* Alternate DNS: 127.16.1.13
* Computer Name: MGMT1-TheGays
* Domain: TheGays.local
## Step 3: After the server restarts, sign into domain admin account. 
## Step 4: Create named domain admin and named account. Sign into named domain admin.
* Administrator account: Administrator@thegays.local
* Named Admin account: Gay-adm
* Named regular account: Gay-reg
## Step 5: Install Features
1. Go to tools in the top right corner, choose install features and roles
2. Install Remote Server Administration tools -> Role Administration Tools -> AD DS and DNS
## Step 6: Add DC1 to list of managed servers

***

# Setting up DC2
## Step 1: Cabling
DC2 should be connected to the LAN. 
## Step 2: Sconfig
* IP: 172.16.1.13
* Netmask: 255.255.255.0
* Gateway: 172.16.1.2
* Preferred DNS: 172.16.1.12
* Alternate DNS: 127.0.0.1
* Computer Name: DC2-TheGays
##Step 3: Installing AD DS
Again, DC2 is a server 2019 core so this role is added using Powershell. First, exit sconfig to the command line and type "Powershell". In Powershell:    

'''    
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools     
'''    

However TheGays.local domain already exists so we don't have to do the step of setting up the forest. Instead we go back to sconfig. 
1. Enter a 1 to edit Domain/Workgroup
2. Specify domain instead of workgroup
3. Input domain and domain administrator information. 

# Step 4: In MGMT1-TheGays promote DC2 to a domain controller. 
<img width="281" alt="Screenshot 2025-04-08 at 9 45 40 PM" src="https://github.com/user-attachments/assets/c44f065d-ed65-4b33-bb58-1e96c8bcec71" />      
       
While promoting, make sure to check off that you want to add this DC to an existing domain.
<img width="533" alt="Screenshot 2025-04-08 at 9 47 14 PM" src="https://github.com/user-attachments/assets/14595049-8113-45d0-b612-15c284519cfd" />    
## Step 5: In MGMT1-TheGays add DC2 to the list of managed servers
## Step 6: In MGMT1-TheGays add A and PTR records for all the VMs so far. 





