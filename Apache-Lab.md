# Setting Up Web01

Required |  Fill in
-- | --
IP Address and Netmask | 10.0.5.4/24
Gateway |  10.0.5.2
DNS | 10.0.5.6
Search Domain | ina.local
Hostname | web01-ina



1. `ifconfig` to check for assigned IP

2. `nmtui` to then `edit the connection`

3. locate the device name

4. use the tab key to navigate

5. change IPV4 configuration to manual

6. `show` the configuration

7. enter address including / notation subnet `10.0.5.4/24`

8. enter the  gateway (upstream) `10.0.5.2`

9. enter DNS `10.0.5.6`

10. enter domain controller `ina.local`

11. make sure there is an X next to automatically connect

12. select ok

<img width="357" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/0110cace-6bb8-45b0-9a0e-ac19d660b767">


13. set system hostname `web01-ina`

14. `quit`

15. `exit`

15. `systemctl restart network`

# Named sudo user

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

