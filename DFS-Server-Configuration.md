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
  
#  Installing File Server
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
> 1. Go to system tools -> Shared Folders -> Shares -> Right-Click -> New Share       
>      
> ![image](https://github.com/user-attachments/assets/c161630f-9a0c-41fa-9870-80ce3cadd12e)      
>       
> 2. set file path to C:\dfs     
>     
> ![image](https://github.com/user-attachments/assets/733e3d72-15d6-493c-ade4-1678fa89881e)    
>     
> 3. Name share dfs1      
>       
> ![image](https://github.com/user-attachments/assets/b8921747-21ca-4607-b978-086b86eaec9b)      
>      
> 4. Allow Domain Admins full access & others read-only access      
> 5. Repeat process for DFS2-Thegays      
>        
> ![image](https://github.com/user-attachments/assets/898b0edd-903f-47a0-a6b7-e3b977ad2110)       
>        
> ![image](https://github.com/user-attachments/assets/2a310dac-3e0b-45e7-ab28-8e53490caa27)      
>      

### Step 4: Testing
![image](https://github.com/user-attachments/assets/78687f98-000f-4392-ab39-aa7ec6fcc9c2)

***
# Installing DFS

### Step 1: Server Manager Install DFS Management Tools on MGMT01
> 1. Server Manager -> manage -> add role or feature
> 2. Role based or feature based installation -> Select Server from Server Pool -> MGMT01-TheGays   
> 3. Install the following features      
>      
> ![image](https://github.com/user-attachments/assets/f8cb8e9e-e189-4ffb-8776-4ee936997021)        
>      
> 4. Install the following roles     
>        
> ![image](https://github.com/user-attachments/assets/41b13805-e689-4736-b786-2218679d29a2)       
>     

### Step 2: Add DFS replication to DFS1 and DFS2
> 1. Add the DFS Replication Server Role to DFS1 and DFS 2      
>      
> ![image](https://github.com/user-attachments/assets/126e98f3-d79b-4dc2-a955-e89e460c1ce7)        
>      
> ![image](https://github.com/user-attachments/assets/b8dbaf7e-4ddf-462a-be63-c55eedfc3727)     

### Step 3: Open DFS Management on MGMT01

***
# Configure DFS
### Step 1: Create a new DFS Namespace
> 1. In the DFS Management module right click on namespaces -> create new
> 2. Select MGMT01 for the server
> 3. Name it "dfsshare"
> 4. Keep it domain based       
>      
> ![image](https://github.com/user-attachments/assets/a8bd265d-bed7-4e92-be70-10ed0fdfe559)      
>    

### Step 2: Create a new folder in dfsshare
> 1. Right click on dfsshare -> new folder
> 2. Add the paths to dfs1 and dfs2
>     
> ![image](https://github.com/user-attachments/assets/7451f7be-c162-4872-b0ed-16b39b02c57f)      
>     
> 3. Select yes so the folders can have replication     
>     
> ![image](https://github.com/user-attachments/assets/9156bb9e-30e6-493b-9f67-dd518c0c9f66)     
>     
> 4. Go through the replicate folder wizard -> Set DFS1 as the primary member -> Select Full Mesh
> 5. Check if WKS1-TheGays can access       
>       
> ![image](https://github.com/user-attachments/assets/9761c0d5-5c04-41a2-9283-b7e4e18ead92)       
>

***
# Group Policy
One of the requirements for this project is: Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. To do this we are going to edit the roaming profiles and home directory group policies.

### Step 1: Create an Organizational Unit for the workstations
> 1. Go to Active Directory Users and Computers on MGMT01-TheGays -> thegays.local -> Top bar Add OU.        
>        
> ![image](https://github.com/user-attachments/assets/e5d1d268-e68d-4175-930b-3a8741db43df)        
>     
> 2. Add WKS to new OU     
>       
> ![image](https://github.com/user-attachments/assets/a1e3898a-ab3b-4d3b-8c18-5fe3fa9c9bf2)      
>      

### Step 2: Create Home directory group policy
> 1. Go to server manager -> Tools -> Group Policy Management
> 2. Create a new GPO       
> 3. Right click on the GPO -> edit
> 4. In the configuration window go to Computer config. -> Administrative Template -> System -> User profile and set user home folder.       
>       
> ![image](https://github.com/user-attachments/assets/69f8a924-aa0b-4fe4-b73b-8a54eaca9e94)      
>     
> 5. Edit the policy
> 6. Apply the policy

### Step 3: create Roaming Profiles group policy
> 1. Go back to the User Profiles
> 2. Go to the Policy "Set Roaming Profile path for all users logging onto this computer"     
> 3. Set the path to your dfsshare
> 4. ```gpupdate /force```

### Step 4: Sign back in as a user
> In the folder
![image](https://github.com/user-attachments/assets/112170f9-0bd3-43e9-90be-2054b03caeb0)

### Step 5: Troubleshooting
I created a new user Emma.Sullivan but when I signed in it was "Unable to sign in user" so I think that maybe because when I set up the dfsshare I made it editable by admins but not users, since the admin account made a folder. 

I'm going to try changing this: 
![image](https://github.com/user-attachments/assets/70d91d73-5f33-4eb7-b166-0ec858bc5d08)
* gpupdate /force
* refresh dfsshare
* add permissions for the folder
![image](https://github.com/user-attachments/assets/9b4fc219-84d5-4e4b-b1b5-a61cd74d8717)
* added change permissions for domain users to the dfsshare
* sign in of emma account worked
IT WORKED!
![image](https://github.com/user-attachments/assets/485e6cc5-4d96-41b1-9b15-f363f3927d9f)















