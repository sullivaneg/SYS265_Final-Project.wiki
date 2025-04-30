# Requirement 1
Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.

## Test 1.1 
In this test we demonstrate that if you shut down DC1 you are still able to use DNS as well as manage AD and login via W1 + W2 + MGMT1.

https://github.com/user-attachments/assets/62bf7429-ec03-48a4-bca7-0357a0f23e65

## Test 1.2 
In this test we demonstrate that if you shut down DC2 you are still able to use DNS as well as manage AD and login via W1 + W2 + MGMT1.

https://github.com/user-attachments/assets/3d9f40d7-2c9e-403a-88d2-d96acccfe65c

***

# Requirement 1.1
Derived - Connectivity Testing for Milestone 1. WKS1, WKS2, and MGMT1 should be able to get to internet resources via fw1 by Name and IP Address.

## Test 1.3
Connectivity Testing for WKS 1.     
![image](https://github.com/user-attachments/assets/5e5bedae-db46-4081-9cb8-e591b568e9b0)

## Test 1.4 
Connectivity Testing for WKS 2.      
![image](https://github.com/user-attachments/assets/d51c2eba-35a4-447b-b176-1bc71fd9f73f)

## Test 1.5
Connectivity Testing for MGMT1.      
![image](https://github.com/user-attachments/assets/a8009c0a-9aac-4787-b9f7-f7f8b2b642e3)

***

# Requirement 2
DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.

## Test 2.1
Demonstrating that DHCP still works on WKS1 after DHCP1 being shut off.       

https://github.com/user-attachments/assets/9f026374-cc31-4937-8147-4d7c2f4ba8d9


## Test 2.2 
Demonstrating that DHCP still works on WKS1 after DHCP2 being shut off.

https://github.com/user-attachments/assets/cdf01b74-ca46-4941-bb60-7fac5e4d6afa

***

# Requirement 3

***

# Requirement 4
Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class to util, using an Ansible playbook.

## Test 4
In this test you will see that nmap was downloaded on UTIL using ansible-playbook. 

<img width="860" alt="Screenshot 2025-04-26 at 8 28 07 PM" src="https://github.com/user-attachments/assets/48555642-1360-40e5-ac2b-428c8f0a4057" />     

![image](https://github.com/user-attachments/assets/fdc393e7-f7db-417b-9ae9-0a4bf365e5f2)

*** 

# Requirement 5
MGMT1, DC1, DC2, DFS1, DFS2, and yoour workstations represent your Active Directory Infrastructure. Your domain should be your groupname.local. Join all Windows systems to the domain and at least one of your Linux systems. 

## Test 5
In the screenshot below you can see all of the computers in our active directory. 
![image](https://github.com/user-attachments/assets/f20f728e-8dbb-4dfc-9e5c-0bf4e08b6a24)

***

# Requirement 6
Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).

## Test 6
In the video below, you can see that the AD group linux-admins allows the user lily.nelsen to utilize the sudo command prefix to edit the sudoers file.

https://drive.google.com/file/d/1q5sUyhc8e4mBvQLhCKLokLt7ldg6UqOa/view?usp=sharing

***

# Requirement 7
Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)

## Test 7.1
I installed docker and docker compose to utilize the following .yml file.

![image](https://github.com/user-attachments/assets/10c0fe7b-6ef0-4760-8fde-42e0075807d3)

## Test 7.2
Once docker and nginx were properly installed, we got the nginx homepage up on WKS1-TheGays.

![image](https://github.com/user-attachments/assets/79069eec-a032-4813-8dc1-233530e12f87)

***
# Requirement 8
Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.

## Test 8.1
W1 can remote w2
![image](https://github.com/user-attachments/assets/66343e30-ba9b-455f-9db0-a32a20c05a61)

## Test 8.2
W2 can remote desktop to W1.
![image](https://github.com/user-attachments/assets/34bafc81-51c5-47a8-9beb-2b92eb5b7d0d)

***

# Requirement 10
Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.

## Test 10
I created a new user emma.sullivan and signed onto W1, every account that has signed onto one of the workstations has their own home directory in the dfsshare now:

![image](https://github.com/user-attachments/assets/2091dd35-03ba-4435-a712-ea048c9f6f4d)

***
# Requirement 11
Use Ansible to install an apt package. 

## Test 11.1
I installed python on Docker-Thegays using apt. 
![image](https://github.com/user-attachments/assets/236e8af8-810e-4ce7-8775-959ee452ef6a)
![image](https://github.com/user-attachments/assets/00c1436c-7e92-45c4-89a9-e00050dc83ea)

## Test 11.2
Testing if python is on docker-thegays
![image](https://github.com/user-attachments/assets/4f8438bd-0015-4d37-aba5-43571569b028)

***
# Requirement 12
Use Ansible to install a yum package.

## Test 12.1
I installed a Python interpreter on DHCP1 using yum in ansible-playbook.
![image](https://github.com/user-attachments/assets/57f35ddd-723b-4e40-a753-259d2811858b)

## Test 12.2 
Testing to see if Python is installed on DHCP1. 
![image](https://github.com/user-attachments/assets/e2638202-693f-48e0-844d-5d9ebd04ca78)

***
# Requirement 13
Use Ansible to add a new Linux local user can be an SSH user or one with a password.

## Test 13.1
Using ansible-playbook to create a new local linux user. 
![image](https://github.com/user-attachments/assets/a87a77fc-4831-4636-baea-60e4eb07d4fa)

## Test 13.2
SSHing into that user.
![image](https://github.com/user-attachments/assets/116d034d-eec2-40f3-acf8-a81c82f10ead)

***
# Requirement 14

##
