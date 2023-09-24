# Process for setting a static IP address on CentOS Linux 

IP Address and Netmask | 10.0.5.3/24

Gateway | 10.0.5.2

DNS | 10.0.5.5

Search Domain | ina.local

Hostname | dhcp01-ina


# 

Switch network adapter to LAN was previously set to WAN

the command for setting hostname and IP: nmtui

edit the connection

select the correct ethernet

![image](https://github.com/InaFricke/SYS-255/assets/112408740/4b259681-1a97-4907-876c-99a415300bb0)

edit hostname (dhcp01-ina)

# Helpfull commands from the lab

`pwd`
`cd /home`
`ls`
`cd ..`
`ls -l`
`man heir`
`~`
`mkdir`
`yum install -y tree`
`groups`
`sudo i`
`history`
`ls -la`
![image](https://github.com/InaFricke/SYS-255/assets/112408740/247d92cc-8dee-4836-8105-6ce01c408e00)


# Add new user

Username: ina
PW: H****S****

1. `useradd ina`
2. `passwd ina`
3. `usermod -aG wheel ina`

![image](https://github.com/InaFricke/SYS-255/assets/112408740/a4054dc4-cbc4-4c1f-9174-509c05b06c2d)
### File setup hierarchy
 
<img width="625" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/e730c2d3-4946-4327-8161-d5de61e890a0">

# 3 Linux commands

