# Vi

1. login to dhcp01

2. enter sudo and PW

3. `vi /etc/ssh/sshd_config`

4. press I to type

<img width="105" alt="image" src="https://github.com/InaFricke/SYS-
255/assets/112408740/c2a41af3-4eae-4817-9910-908d7c8e34a6">

<img width="198" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/0511e701-7618-46bf-9396-c50d42b1911d">
switch to no

5. delete the # to uncomment it

7. esc

6. : wq

7.` sudo systemctl restart sshd`

8. attempt ssh on wks01 3 times with r

`ssh root@dhcp01-ina`

<img width="745" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/6f32207c-96ba-4ce9-bd10-e9be718f0408">

