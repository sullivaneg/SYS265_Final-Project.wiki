# Introduction

***
# Group Policy Remote Desktop
[SOURCE](https://learn.microsoft.com/en-us/answers/questions/1659509/group-policy-enable-remote-desktop-on-pcs-select-a)

1. Go to Group Policy Mangement in MGMT01-Thegays
2. In the WKS group - add new GPO
2. Computer config -> Policies -> Administrative Templates -> Windows Components -> Remote Desktop Services -> Remote Desktop Session Host -> Connections
3. Allow users to connect remotely by using remote desktop services
![image](https://github.com/user-attachments/assets/85b8c63e-78a3-4df1-83be-6638ee9451b7)

***
#Group Policy Wallpaper

1. Download an image
2. Store it in \\dfs1-thegays\dfs1\domain-files\images