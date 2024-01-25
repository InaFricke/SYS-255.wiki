# Setting Up Blog01


link to lab: https://docs.google.com/document/d/1Yf4omb9Pmdcs3XWryZQOPSbHlOEanyYGunWBrC2tSd4/edit#heading=h.ok7cnz9eve7y\

WordPress link: https://www.layerstack.com/resources/tutorials/Install-WordPress-on-Linux-Cloud-Servers

https://www.dokuwiki.org/install:centos



Required |  Fill in
-- | --
IP Address and Netmask | 10.0.5.20/24
Gateway |  10.0.5.2
DNS | 10.0.5.6
Search Domain | ina.local
Hostname | blog01-ina

Switch from WAN to LAN

1. `ifconfig` to check for assigned IP

2. `nmtui` to then `edit the connection`

3. locate the device name

4. use the tab key to navigate

5. change IPV4 configuration to manual

6. `show` the configuration

7. enter address including / notation subnet `10.0.5.20/24`

8. enter the  gateway (upstream) `10.0.5.2`

9. enter DNS `10.0.5.6`

10. enter domain controller `ina.local`

11. make sure there is an X next to automatically connect

12. select ok


![image](https://github.com/InaFricke/SYS-255/assets/112408740/52ca3b53-83bf-4128-bbe0-f96851cca397)


13. set system hostname `blog01-ina`

14. `quit`

15. `exit`

15. `systemctl restart network`

# Named sudo user


root : 32Railroad!

1. `useradd ina`

2. `passwd ina`

3. `usermod -aG wheel ina`

# Dissable Root login for SSH

2. enter sudo and PW

3. `vi /etc/ssh/sshd_config`

4. press I to type


<img width="198" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/0511e701-7618-46bf-9396-c50d42b1911d">


switch yes to no

5. delete the # to uncomment it

7. esc

6. : wq

w= writes it
q= quits vi

7. run ` sudo systemctl restart sshd`

8. `systemctl restart sshd`

# Update DNS

![image](https://github.com/InaFricke/SYS-255/assets/112408740/860f47f2-fb32-4260-8cbe-855ca7cb62e1)

Make sure box is checked to update associated PTR record

# AD SSH

1. `ssh ina@blog01-ina`

2. used my blog01 password ina : 32!2003

![image](https://github.com/InaFricke/SYS-255/assets/112408740/9349503d-458f-47e0-86f2-1a43d59b0fb7)

# Running Apache

1. `sudo yum install httpd`

2. wait for it to say complete

3. Add ports 80/tcp & 443/tcp or HTTP and HTTPS defined services to your firewall permanently

`firewall-cmd --zone=public --add-port=80/tcp --permanent`

`firewall-cmd --zone=public --add-port=443/tcp --permanent`

`sudo firewall-cmd --reload`

Helpfull link:  https://docs.rackspace.com/docs/allow-web-traffic-in-a-firewalld-software-firewall

![image](https://github.com/InaFricke/SYS-255/assets/112408740/6e911302-e11d-4758-a75e-4b73f5e3d2b4)

4.

`systemctl enable httpd`

`systemctl start httpd`

ssh is port 22

https://www.layerstack.com/resources/tutorials/Installing-Apache-server-on-Linux-Cloud-Servers

5. on WKS enter `blog01-ina/` into google

![image](https://github.com/InaFricke/SYS-255/assets/112408740/bc95738f-e677-4873-a193-7c65b77df249)

### SKIP 

6. 
<img width="248" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/ea7b40ac-ee3e-4042-ac34-c3aae6571ffa">

`sudo -i`
`cd /etc/httpd/conf.d`
`rm welcome.conf`

7. 
<img width="235" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/84a7137e-17ec-44ff-a53e-339a0a9eb117">

8. 

a. `i` to incert text

b. `welcome to Ina's First Attempt`

c. `esc` to exit incert

d. `:wq` to save and quit

### SKIP END

# PHP

1. `yum install -y php`
 
This can be done from anywhere on blog01 I ran it from root

2. 
`systemctl restart httpd`

`systemctl status httpd`


### SKIP START
3. 
from the HTML directory
`vi index.php`

4. `i` to insert

5. enter the following

<img width="304" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/1391aec0-3101-40a8-a58c-c549615d4ff5">

6. on google enter web01-ina/index.php

### SKIP END

# Install realmd

1. `date` to check they will merge well

2. `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`

# Join the domain

1. 
`realm join --user=ina.fricke-adm@ina.local ina.local`
![image](https://github.com/InaFricke/SYS-255/assets/112408740/b85d61c6-cb0a-45a0-9966-93e9c92356e8)

2.
`realm list`

![image](https://github.com/InaFricke/SYS-255/assets/112408740/be416997-4af4-4075-b78c-9c430134b9c6)

3. Test by checking if a domain-joined user can SSH into web01

![image](https://github.com/InaFricke/SYS-255/assets/112408740/a1d2b3c7-e6f5-48d0-8f3a-8302b4cee51a)


# Install WordPress

1. `sudo yum install mysql`

2. 







