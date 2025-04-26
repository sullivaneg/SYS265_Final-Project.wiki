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
<img width="1498" alt="image" src="https://github.com/user-attachments/assets/7662d7fd-6d74-4208-9ced-64faea7eff90" />

***

