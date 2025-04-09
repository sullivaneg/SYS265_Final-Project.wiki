# Overview
We have three boxes involved in creating the high availability domain controller. We have DC1 and DC2, two Windows Server Core boxes that will be our two domain controllers. And we have mgmt1, which is our windows management box. The goal of this step is to utilize two domain controllers in order to create redundancy and availability within a domain in the event that one of the controllers is down. If one of the domain controllers were down, the goal is that the domain would still be usable and rely on the other domain controller until both were up and running again (Evans, et al. (My final project for SYS 255)).

***
## Setting up DC1
1. Add Active Directory Domain Services to DC1.
2. 
Promote ad01-maxx to a domain controller and create a new forest called maxx.local
When setting up a new DNS in the DNS Zone Wizard, be sure to check the box for adding this zone “To all DNS servers running on the domain controllers in this domain: maxx.local”. This will speed up the process for replicating the scope of the zone, meaning that you only have to add records on one server for them to be added to both 
