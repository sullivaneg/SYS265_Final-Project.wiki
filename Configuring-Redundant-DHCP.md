# Introduction
In this step of our final project, we will be configuring DHCP1 and DHCP2 to be redundant DHCPs. 

***

# Setting up DHCP1

### Step 1: Sign in and create named sudo user
> 1. Sign in using default credentials
> 2. ```useradd gay-adm```
> 3. ```passwd gay-adm``` 
> 4. ```usermod -aG wheel gay-adm```
> 5. Exit and sign in as named sudo user

### Step 2: Edit Network Configuration
> 1. ```nmtui```
> 2. Edit a connection -> ens192 -> edit...
> 3. IPv4 Configuration -> Manual -> Show
> * * Add 172.16.1.10/24 to addresses
> * * Add 172.16.1.2 to Gateway
> * * Add 172.16.1.12 and 172.16.1.13 to DNS servers
> * * Search Domains - thegays.local
>     
> ![image](https://github.com/user-attachments/assets/f43f32a5-d266-4065-98e8-09ecfd8d0241)    
>     
> 4. back -> Set System Hostname    
>    
> ![image](https://github.com/user-attachments/assets/40729c71-9a73-4414-95ce-9b6311ec72b0)     
>    

### Step 3: Install DHCP Services
> 1. ssh into DHCP1 from DC1: ```ssh gay-adm@172.16.1.10```
> 2. ```sudo dnf install dhcp-server```     
>     
> ![image](https://github.com/user-attachments/assets/e8ea9978-cce6-4467-8731-ab4997b5046a)     
>    

### Step 4: Configuring DHCP Services
> 1. Vi /etc/dhcp/dhcpd.conf
> 2. Add the following.    
>    
> ![image](https://github.com/user-attachments/assets/656decfe-c04c-4071-8267-8d1b9315429d)
> 
> I was using PowerShell to ssh in but then PowerShell started getting funky and putting random characters all over my nano file so that's why I'm directly in the DHCP VMS.    
> This will allow DHCP to switch to DHCP2 if DHCP1 fails.

### Step 5: Configure Firewall to allow dhcp
> 1. ```firewall-cmd --permanent --add-service dhcp```
> 2. ```firewall-cmd --permanent --add-port 647/tcp``` This is the failover port
> 3. ```firewall-cmd --permanent --add-port 67/udp``` DHCP port
> 4. ```firewall-cmd --permanent --add-port 68/udp``` DHCP port
> 5. ```firewall-cmd --reload```
> 6. ```firewall-cmd --list-all```
> 7. ```systemctl enable dhcpd```
> 8. ```systemctl start dhcpd```

***
# Setting up DHCP2

### Step 1: Sign in and create named sudo user
> 1. Sign in using default credentials
> 2. ```useradd gay-adm```
> 3. ```passwd gay-adm``` 
> 4. ```usermod -aG wheel gay-adm```
> 5. Exit and sign in as named sudo user

### Step 2: Edit Network Configuration
> 1. ```nmtui```
> 2. Edit a connection -> ens192 -> edit...
> 3. IPv4 Configuration -> Manual -> Show
> * * Add 172.16.1.11/24 to addresses
> * * Add 172.16.1.2 to Gateway
> * * Add 172.16.1.12 and 172.16.1.13 to DNS servers
> * * Search Domains - thegays.local
>     
> ![image](https://github.com/user-attachments/assets/03d721b7-1c9e-4461-afcf-f98e0ca75848)     
>     
> 4. back -> Set System Hostname    
>    
> ![image](https://github.com/user-attachments/assets/2699c359-cb38-42e2-a488-64ed9a72501d)     
>    

### Step 3: Install DHCP Services
> 1. ssh into DHCP1 from DC1: ```ssh gay-adm@172.16.1.11```
> 2. ```sudo dnf install dhcp-server```         
>    

### Step 4: Configuring DHCP Services
> 1. Vi /etc/dhcp/dhcpd.conf
> 2. Add the following.    
>     
> ![image](https://github.com/user-attachments/assets/264b12a0-7f11-4631-9283-76b08d193670)     
>


### Step 5: Configure Firewall to allow dhcp
> 1. ```firewall-cmd --permanent --add-service dhcp```
> 2. ```firewall-cmd --permanent --add-port 647/tcp``` This is the failover port
> 3. ```firewall-cmd --permanent --add-port 67/udp``` DHCP port
> 4. ```firewall-cmd --permanent --add-port 68/udp``` DHCP port
> 5. ```firewall-cmd --reload```
> 6. ```firewall-cmd --list-all```
> 7. ```systemctl enable dhcpd```
> 8. ```systemctl start dhcpd```

***
# Test that it works
### Step 1: Add WKS1-TheGays to the dhcp server. 
> 1. In WKS1-TheGays: Navigate to "Network and Internet Settings" -> "Network and Sharing Center" -> "Ethernet0" -> Properties
> 2. Go to IPv4 Properties   
> 3. Click on "Obtain an IP address automatically"
> 4. Go to powershell ```ipconfig /all```
> 5. ```ipconfig /release```
> 6. ```ipconfig /renew```
> 7. ```ipconfig /all``` You should see that WKS1-TheGays is getting it's dhcp ip address from 172.16.1.10.    
>    
> ![image](https://github.com/user-attachments/assets/05ab00a7-e8bd-440c-9171-536a3c2a1b29)    
>

### Step 2: Kill DHCP1, release and renew
> 1. Power off DHCP1    
>    
> ![image](https://github.com/user-attachments/assets/127475f5-63ef-4119-9f15-65d58f5ed7a9)    
>    
> 2. Go back to WKS1-TheGays
> 3. ```ipconfig /release```
> 4. ```ipconfig /renew```
> 5. ```ipconfig /all``` and you should see that the WKS is now getting leased an ip from 172.16.1.11    
>    
> ![image](https://github.com/user-attachments/assets/bffb76d9-2783-4c59-ab85-1097101bcc06)    
>    

***


# Conclusion
At the end of this lab we now have two DHCP servers that are redundant. So in our infrastructure if our main DHCP server goes down, the second DHCP server steps in.