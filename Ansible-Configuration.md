# Ansible on MGMT02 Configuration

## Installing Ansible

`sudo apt install ansible sshpass python3-paramiko`

## Creating an Inventory File

1. Create the following directories in your home directory.
   1. `mkdir ansible/roles`
2. Navigate to the "roles" directory and execute the following commands.
   1. `touch inventory.txt`
   2. `echo DHCP1-TheGays >> inventory.txt`
   3. `echo DHCP2-TheGays >> inventory.txt`

## Setting Up Passwordless Login

1. Create sudo users on each machine with the same password. They can be named whatever you desire.
2. Using `ssh-keygen`, generate a public and private key. You can share these keys to a specific user by using the command `ssh-copy-id deployer@DHCP1-TheGays`
3. Once those are copied over, you should be all set for passwordless login.

## Pinging The Machines in Your Inventory

1. Execute the ping function from ansible using this command within the roles directory we created in the first section. 
   1. `ansible all -m ping -i inventory.txt`
2. You should get something like this when running this command.

![image](https://github.com/user-attachments/assets/b58e592f-5d78-4297-9e89-15c44bd91f9f)


***

# Adding Util to Ansible

### Step 1: Create deployer account on Util-TheGays
> 1. ```sudo useradd deployer```
> 2. ```sudo passwd deployer```
> 3. ```sudo usermod -aG wheel deployer```
> 4. Exit out and sign back in as deployer

### Step 2: Copy rsa key to Util
> 1. ssh into mgmt02-TheGays from mgmt01-TheGays
> 2. ```ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@Util-TheGays```

### Step 3: Attempt Passwordless Login
> 1. ```eval $(ssh-agent)```
> 2. ```ssh-add -t 14400```
> 3. ```ssh deployer@Util-TheGays```      
>        
> ![image](https://github.com/user-attachments/assets/701ad62b-7571-4848-b7dc-c0c5d9f80373)      
>       
> Passwordless Login works!

### Step 4: Add Util to Ansible
> 1. Add Util to inventory.txt
> 2. Add DHCP and UTIL groups     
>       
> ![image](https://github.com/user-attachments/assets/e023d41f-9c69-4c8d-a7ed-b5e04b9d9639)     
>   

***
# Installing nmap using Ansible Playbook

### Step 1: Flight Check
> 1. Check that we can ping all hosts in inventory.txt    
>    
> ![image](https://github.com/user-attachments/assets/f7634f1a-de77-4440-a3b5-c2744a4657ac)
> 

### Step 2: Create nmap playbook
> 1. Navigate to ~/ansible/roles
> 2. Create a directory called nmap-installation
> 3. Create a file within that directory called install_nmap.yml
>      
> ![image](https://github.com/user-attachments/assets/02bdaef3-ec01-4e9b-bb02-f1a94134ca47)      
>     
> 4. ```ansible-playbook -i inventory.txt /nmap-installation/install_nmap.yml```    
>    
> ![image](https://github.com/user-attachments/assets/9a0af293-b4b4-42a2-ade7-cdebff1a7cd1)     
>


***

***
# Troubleshooting
### Problem 1
I could passwordless ssh into all of the boxes in inventory.txt but I couldn't escalate to sudo without a password.

### Solution 1
I didn't set this boxes up so I wasn't quite sure what Lily had and hadn't done but I discovered that the sudo file wasn't on every machine, just MGMT2-TheGays. So I added the sudoer file to all the boxes. It's fixed!
