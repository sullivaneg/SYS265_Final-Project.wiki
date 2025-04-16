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
> 1. Vi /etc/dhcp/dhcp.conf
> 2. Add the following.    
>    
> ![image](https://github.com/user-attachments/assets/57dba87e-8eba-411b-8795-4b079c5591fb)   
>    
> This will allow DHCP to switch to DHCP2 if DHCP1 fails.

### Step 5: Configure Firewall to allow dhcp
> 1. ```firewall-cmd --permanent --add-service dhcp```
> 2. ```firewall-cmd --reload```
> 3. ```firewall-cmd --list-all```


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
> ![image](https://github.com/user-attachments/assets/e8ea9978-cce6-4467-8731-ab4997b5046a)     
>    

### Step 4: Configuring DHCP Services
> 1. Vi /etc/dhcp/dhcp.conf
> 2. Add the following.    
>    
> ![image](https://github.com/user-attachments/assets/57dba87e-8eba-411b-8795-4b079c5591fb)   
>    
> This will allow DHCP to switch to DHCP2 if DHCP1 fails.

### Step 5: Configure Firewall to allow dhcp
> 1. ```firewall-cmd --permanent --add-service dhcp```
> 2. ```firewall-cmd --reload```
> 3. ```firewall-cmd --list-all```

