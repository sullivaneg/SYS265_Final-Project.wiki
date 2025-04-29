# MGMT-02 Configuration

## Named User & Network Config

1. Create a new user using the following commands, and add them to the sudo group.
   1. `sudo adduser gay-adm` (Follow the prompts accordingly)
   2. `sudo usermod -aG sudo gay-adm`
2. Edit the default netplan file to include the following information contained in the screenshot below. (`sudo nano /etc/netplan/insert-netplan-file-here)

![image](https://github.com/user-attachments/assets/f70a517b-3405-4002-a6ba-bdabfa685209)

3. Install ansible controller onto MGMT-02
   1. Using the following command on mgmt02, saying y(es) to the prompts, you should have a fresh ansible install.
      1. `sudo apt install ansible sshpass python3-paramiko`
   2. When running `ansible --version` you should see a result similar to the screenshot below.

![image](https://github.com/user-attachments/assets/1a494cf0-2cd1-489b-b97d-265e68388b7e)

***

# MGMT02-Troubleshooting - SOLVED
Issue: Lily told me that MGMT can ping by hostname outside of the network but not within the network. -Emma 

### YAML FILE!
The Netplan configuration file needed a search domain. I added one line to the config file. Then I did ```sudo Netplan generate``` and ```sudo Netplan apply```.     
     
<img width="804" alt="Screenshot 2025-04-17 at 7 19 54 PM" src="https://github.com/user-attachments/assets/5e926246-db16-4960-839f-a039011c4db3" />

Now pinging by hostname within the domain works!    
<img width="755" alt="Screenshot 2025-04-17 at 7 25 45 PM" src="https://github.com/user-attachments/assets/3ea4a078-03fe-4eaf-b30e-f37aeb8e35a9" />

***

# Domain Joining MGMT02
### Step 1: Install realms
> 1. ```sudo -I```
> 2. ```apt update```
> 3. ```apt install realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit```     
>      
> ![image](https://github.com/user-attachments/assets/c085f4cc-6c7e-4482-922c-3ee2862b177c)       
>     

### Step 2: Check that DNS is working
> 1. ```ping -c 1 mgmt01-TheGays```       
>      
> ![image](https://github.com/user-attachments/assets/7878770b-2f41-4906-8646-7c410c099485)       
>      

### Step 3: Realm Join
> 1. ``` sudo realm discover thegays.local```       
>       
> ![image](https://github.com/user-attachments/assets/fee35d1b-9af2-4012-be60-b531817cb6c3)      
>     
> 2. Check that required packages are installed ```sudo apt install sssd-tools sssd libnss-sss libpam-sss adcli samba-common-bin```
> 3. ```realm join --user=gay-adm@THEGAYS.LOCAL THEGAYS.LOCAL```
> 4. ```realm list``` should verify that we are in the domain       
>        
> ![image](https://github.com/user-attachments/assets/2cdb6418-6963-4072-9496-6a1825a9bd5f)          
>      
