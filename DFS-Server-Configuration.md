# DFS Server Configuration

# Networking

1. Use sconfig to set up computer name, domain, and static IPs.
   1. Set hostname using the "2." option.
![image](https://github.com/user-attachments/assets/c44c3e20-50da-4e99-88eb-04e16bc7a099)

   2. Set static IP and DNS servers by selecting the "8." option and then using the following image as a reference, set your Primary and Secondary DNS, static IP, and Default Gateway.

![image](https://github.com/user-attachments/assets/f4369e4d-dc0f-4f94-9ae0-7889cdcefcd3)

   3. Then, return to the main selection menu, select option 1 and follow the prompts to connect to your domain.

![image](https://github.com/user-attachments/assets/3a47c127-644a-4536-b828-0c0b95f49a85)

2. Add DNS AAA & PTR Records for the two new boxes on both DNS servers.

![image](https://github.com/user-attachments/assets/deaad2ea-882e-4a91-8aef-943db51fc8de)

![image](https://github.com/user-attachments/assets/805b389a-326d-4797-96fe-5e10bb41cf07)

3. On Server Manager in MGMT01, select the "Manage" button and then click "Add Server".

![image](https://github.com/user-attachments/assets/d2e67ed9-a88e-4f1b-ae69-9caf18da670a)

4. Then you can use the search bar to find both the servers you're looking for. 

![image](https://github.com/user-attachments/assets/82ef6623-eed7-4227-a705-844825b7aef8)

5. Now you're all set to begin setting up your DFS. 

***
  
#  Installing DFS
### Step 1: Install File server role 
> 1. Server Manager -> Manager
> 2. Role-based or feature-based installation 
> 3. Select Server from server pools -> DFS1
> 4. Add Server Roles.      
>     
> ![image](https://github.com/user-attachments/assets/26b3b016-6352-4c0f-849c-50430d641f83)       
>      
> 5. Repeat for DFS2

### Step 2: Go into Computer Manager for DFS 1 (TROUBLESHOOTING)
> 1. Error:      
>      
> ![image](https://github.com/user-attachments/assets/e3aa8ebe-5a9e-49dc-9740-60271bb3a0dc)      
>      
> 2. From googling the first 2 lines of the error I found this solution: https://www.wintips.org/fix-computer-cannot-be-connected-you-must-enable-com-network-access-in-windows-firewall/
> 3. We're going to enable the COM+ Network Access rule on Active Directory computers to fix this issue for both DFS1 and DFS2
> 4. In server Manager -> Manage -> Add Roles or Features
> 5. Role based or Feature-Based Installation
> 6. Server -MGMT01-TheGays -> Features -> Group Policy Management -> Install
> 7. In Server Manager -> Tools -> Group Policy Management
> 8. Under domains select thegays.local -> right click on Default Domain Policy -> edit.       
>         
> ![image](https://github.com/user-attachments/assets/33850603-9e5b-4906-bd53-83bd0749a18b)       
>      
> 9. Navigate to Computer Configuration\Policies\Administrative Templates\Network\Network Connections\Windows Firewall\Domain Profile.     
>       
> ![image](https://github.com/user-attachments/assets/3ac5ba14-6da9-48c8-be18-9bc3319b64c0)       
>      
> 10. In the right pane double click on: Windows Firewall: Allow inbound remote administration exception
> 11. Check Enabled and click okay       
>       
> ![image](https://github.com/user-attachments/assets/666b7d1f-f31b-41ec-8f56-20e230473989)        
>       
> 12. Open Command Prompt as administrator -> ```gpupdate /force```

### Step 3: Go into Computer Manager for DFS 1 





