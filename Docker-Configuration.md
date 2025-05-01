# Docker Configuration

## Box Configuration

1. `sudo hostnamectl set-hostname docker-TheGays`

2. `sudo adduser gays-adm`
   1. Follow the prompts given to set password.
   2. Add user to sudo group: `sudo usermod -aG sudo gays-adm`

3. Netplan yaml file

![image](https://github.com/user-attachments/assets/a7dd6f86-17bc-4f86-8e92-ccff0125c3d3)

## Docker Installation

1. Update packages.
   1. `sudo apt update`
2. Install prerequisite packages for docker.
   1. `sudo apt install apt-transport-https ca-certificates curl software-properties-common`
3. Add GPG key for docker repo into your system.
   1. `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
4. Add docker repo apt sources
   1. `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`
5. `apt-cache policy docker-ce`
6. Install docker.
   1. `sudo apt install docker-ce`

Source: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

## Using MediaWiki with Docker

1. We tried to use MediaWiki, however it ended up proving to be more trouble than it's worth, so we switched to nginx.

Source: https://hub.docker.com/_/mediawiki

## Using nginx with Docker

1. Your docker-compose.yml file should look something like this...

![image](https://github.com/user-attachments/assets/727d328e-108b-4b40-ab22-695c9ee8b3a1)

Source: https://stackoverflow.com/questions/69991202/how-do-i-set-up-docker-and-nginx-for-local-development

![image](https://github.com/user-attachments/assets/b21e774a-bf97-47d9-84eb-072a41c62d83)

![image](https://github.com/user-attachments/assets/4c6c99b0-78de-4a77-8020-5d1dbec1d2a8)

# Adding Docker to Ansible

### Step 1: Create deployer account on Docker-TheGays
> 1. ```sudo useradd deployer```
> 2. ```sudo passwd deployer```
> 3. ```sudo usermod -aG sudo deployer```
> 4. Exit out and sign back in as deployer




