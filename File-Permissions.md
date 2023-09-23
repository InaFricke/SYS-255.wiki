# Linux File Permissions  

1. `useradd ___`

useradd Bob, Fred, Alice

2. `passwd _____`

passwd Bob #32Railroad

3. Ls /home to check they were added

4. to view directory permissions

![image](https://github.com/InaFricke/SYS-255/assets/112408740/167b8455-2553-40d3-9a79-f8ed42ad6344)

`ls -ld /home/alice`

5. add marketing and management

`sudo groupadd marketing`
`sudo groupadd managment`

6. `mkdir ____-`

to make marketing and management directories

7. 

`usermod -aG marketing Bob`

`usermod -aG marketing Fred`

`usermod -aG managment Alice`

