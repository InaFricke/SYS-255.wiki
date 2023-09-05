# ADDS

### Helpful links
vcenter02.cyber.local

### Check 
win10 can ping 10.0.5.2
Successful ping

#### Ping 
a diagnostic tool that does ICMP
DNS name to number

ping name and IP to test the DNS

# Server 2019
Adjust network adapter to SYS255LAN


Admin PW: champlain google one

Open Server Manager

Bottom right (TV symbol) 

Ethernet

change adapter options

Ethernet 0
 1pv4 properties

### Set internet

IP Address:  10.0.5.5
Netmask: 255.255.255.0
Gateway 10.0.5.2 (Make sure fw01 is running).
DNS 10.0.5.2

### re-name
Search in settings "Re-name"
ad01-ina

Reboot

### Check network connectivity

whoami -to make sure the name change worked

ping -google.com and 8.8.8.8 to check DNS and internet connectivity

### Add role

F5 reloads page

Select manage > add roles and features > wizard starts use defaults > select Active directory domain services under server roles > add features > restart destination server

Had to force restart did not do it automatically for some reason.

## Promotion

Select Add a New forest
set root name to 

ina.local

DSRM password: My Champlain Google +DSRM

## DNS Error

ran whoami to check that I was admin

create a new hostname under local

fw01-ina
<img width="263" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/46c8a678-1ad7-417a-8090-d2cfc6b199a2">

successful ping of fw01-ina

## Reverse DNS

<img width="566" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/200eb21a-b2b1-409c-a732-833561fcd7e3">
Add new PTR record 

complete wizard
<img width="566" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/eaf36574-0e97-4dec-abe9-0b26e58962f3">


## Named domain users

<img width="329" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/8ef6679e-d42d-447a-bb6d-e0dfc3dca7f6">

ina.fricke-adm
H****S**11
added to the admin group

new user
ina.fricke
H****S**22

## WKS01

ethernet>properties>ipv4>properties> 10.0.5.5

<img width="435" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/b352cc9a-1e73-46fc-9b1b-36e5de1fe5de">

For some reason, it does not know the name of the server

ping ina.local worked

### Joining WKS01 to your new domain

settings>change workgroup name

## Troubleshooting
<img width="568" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/32714df6-8d95-4f32-bc31-874fbf62a8c4">

WKS01 said server unknown After a quick Google search I believe it was because I configured the reverse lookup zone incorrectly. There was know IP adress configured so I entered 10.0.5.2

did not fix it

I forgot to add the A record for both the firewall and the AD

## Explore Active Directory and DNS, and a number related tech/terms.

active directory stores information about objects and makes them easier for administrators to find
### **Records**

DNS records are created and stored in the zone file

can be thought of as listings or directories

they are used to direct DNS queries to the correct place

<img width="770" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/0a3b09b3-0c9b-482b-8afc-4ad695681d83">

helpful website/ research source: https://constellix.com/news/dns-record-types-cheat-sheet







