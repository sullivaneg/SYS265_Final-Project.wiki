# Ansible on MGMT01 Configuration

## Installing Ansible

`sudo apt install ansible sshpass python3-paramiko`

## Creating an Inventory File

1. Create the following directories in your home directory.
   1. `mkdir ansible/roles`
2. Navigate to the "roles" directory and execute the following commands.
   1. `touch inventory.txt`
   2. `echo DHCP1-TheGays >> inventory.txt`
   3. `echo DHCP2-TheGays >> inventory.txt`
3. Then execute the ping function from ansible using this command. 
   1. `ansible all -m ping -i inventory.txt`