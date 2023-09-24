

# SSH
1. `ssh ina@dhcp01-ina`
2. yes
3. HappySky 11

# Installing DHCP

1. `pwd`

2. `hostname`

3. `whoami`

4. `sudo yum install dhcp`

5. password

![image](https://github.com/InaFricke/SYS-255/assets/112408740/b20ede11-5835-45d1-92c1-d75ce180f0c3)

# Configuring DHCP Services

1. enter root by the command `sudo -i`

2. `vi /etc/ dhcp/dhcp.conf`

press `i` to start typing `esc` to get out of it

3. 
![image](https://github.com/InaFricke/SYS-255/assets/112408740/77b5fbe4-9ee7-4d89-8312-a4fcff1e7cda)

4. to fully exit hit **esc** then `:` to start typing `w` to write the contents to the file and `q` to quit

`:wq`

6. `cat /etc/ dhcp/dhcp.conf` file path to check

7. `systemctl start dhcpd`

8.  `systemctl status dhcpd`

# Enabling the service to start at boot.

Forgetting to enable a service to start on boot will cause the service to fail when the system is rebooted.  Remember this if a service worked fine one day and does not after a reboot.  

1. `systemctl enable dhcpd`
![image](https://github.com/InaFricke/SYS-255/assets/112408740/e2e2ba59-edd6-43ea-8f3a-c1c3a4cb17bd)

# Configuring the Firewall to allow incoming DHCP requests

The default configuration on CentOS is to enable the firewall and allow both ICMP and SSH requests in.  The DHCP server will not work until we enable the firewall.  We will be using firewalld and the firewall-cmd utility to make this happen.  The “firewall-cmd --list-all” option shows the default firewall that allows dhcpv6-client (not to be confused with dhcp server) and ssh.  We will add the dhcp service (as opposed to its ports).

The following syntax adds the ports associated with dhcp permanently.  The --permanent flag is important.  If you fail to add this, the next time you reboot, your changes will be lost.  Make sure you reload the firewall to invoke the change.  List all the rules and make sure your dhcp service has been added.

1. ![image](https://github.com/InaFricke/SYS-255/assets/112408740/09c54b4a-3dba-4528-a97a-6f3143d7a972)

2. `exit`

3. `exit`

# Windows 10 DHCP Client

![image](https://github.com/InaFricke/SYS-255/assets/112408740/311ec8a4-1fd6-4d6e-a0bc-9665319bebd2)

![image](https://github.com/InaFricke/SYS-255/assets/112408740/30276371-8544-47f7-a603-efee6dacf77b)

# Deliverable 1 (WKS01 ipconfig/all)
![image](https://github.com/InaFricke/SYS-255/assets/112408740/c3f9b5f3-7cc9-44e9-914e-2acac6e7e2ea)


I could not get grep and filter to work

<img width="521" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/cb88c527-a30b-4cb2-b0e2-0c8e6800a8ae">

#  DHCP log associated  request for DHCP information

`dhcp01`: find the DHCP log associated with wks01's request for DHCP information

`sudo` = raises our privileges because /var/log/messages is owned by the root user.

`cat` = writes the file /var/log/messages to the screen\

`|` = Called ‘pipe’, & sends the output of the previous command to the next commandgrep 

wks01-yourname = filters input for the string ‘wks01-yourname’.

the command failed and I was only able to use `sudo cat /var/log/messages`

# Wireshark

`ipconfig /release`

`ipconfig /renew`

<img width="663" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/19a0730e-26b1-4e94-bfb0-201e80e8fd72">

# Default lease time

`vi /etc/dhcp/dhcpd.conf`


`sudo systemctl restart dhcpd`

<img width="342" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/fea79f4d-c33b-4b92-9589-294460f0cdd3">

<img width="924" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/be69b7fe-4644-4eae-aae2-0717fe9ea8f1">

<img width="756" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/f349bf8c-9f91-4280-8964-0049d6def811">


