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

press i to start typing 

esc to get out of it

3. 
![image](https://github.com/InaFricke/SYS-255/assets/112408740/77b5fbe4-9ee7-4d89-8312-a4fcff1e7cda)

4. esc

5. `:wq`

6. `cat /etc/ dhcp/dhcp.conf` file path to check

7. `systemctl start dhcpd`

8.  `systemctl status dhcpd`

