# Vi

1. login to dhcp01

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

8. attempt ssh on wks01 3 times as root to test

`ssh root@dhcp01-ina`

<img width="745" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/6f32207c-96ba-4ce9-bd10-e9be718f0408">

