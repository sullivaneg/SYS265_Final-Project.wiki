### FW1-TheGays

* WAN - em0 - 10.0.17.225
* LAN - em1 - 172.16.1.2

## Configuration

![image](https://github.com/user-attachments/assets/67e09491-2970-4063-82b7-453fef20a6d0)

1. Select Option 1 (Assign Interfaces)
2. Set the interfaces according to the above instructions.
   1. WAN - em0
   2. LAN - em1
3. Once complete, select Option 2 (Select Interface(s) IP Addresses)
   1. Set up the interfaces addresses similar to the screenshot below.

![image](https://github.com/user-attachments/assets/e37714a8-eb87-4bc9-9d3d-d09e9f604070)
![image](https://github.com/user-attachments/assets/4ebf84aa-2c1e-4f96-9663-7fc30a6da3ac)

4. Do a similar setup for the LAN interface, with the IP address being 172.16.1.2.
5. On MGMT01-TheGays, proceed to a web browser and navigate to the LAN IP address listed above.
6. Login with the default pfsense credentials of...
   1. Username: admin
   2. Password: pfsense