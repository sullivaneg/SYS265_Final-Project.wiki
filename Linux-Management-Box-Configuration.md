# MGMT-02 Configuration

## Named User & Network Config

1. Create a new user using the following commands, and add them to the sudo group.
   1. `sudo adduser gay-adm` (Follow the prompts accordingly)
   2. `sudo usermod -aG sudo gay-adm`
2. Edit the default netplan file to include the following information contained in the screenshot below. (`sudo nano /etc/netplan/insert-netplan-file-here)
