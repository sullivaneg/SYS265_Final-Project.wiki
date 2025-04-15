# Util Configuration

1. Add user using the following commands.
   1. `sudo useradd gay-adm`
   2. `sudo passwd gay-adm`
   3. `sudo usermod -aG wheel gay-adm`
2. Set up networking using `nmtui` following the screenshot below.

![image](https://github.com/user-attachments/assets/1614af18-7ae1-4e23-a081-4da39635fde3)

3. Install and configure realm and domain join util-TheGays using the following commands.
   1. 'sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd'
   2. `realm join --Gay-adm@THEGAYS.LOCAL THEGAYS.LOCAL`
   3. `realm list`
4. When running `realm list` successfully, it should look like this.
![image](https://github.com/user-attachments/assets/7bd5016a-7004-4e13-a484-d1d933b2ffcc)
