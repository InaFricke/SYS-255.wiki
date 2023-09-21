# Linux File Permissions  

1. `useradd ___`

useradd Bob, Fred, Alice

2. `passwd _____`

passwd Bob #32Railroad

3. Ls /home to check they were added

<img width="192" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/b88aebe3-8ebe-4086-92f5-3fb52f490cd8">

4. to view directory permissions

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

