# When In Doubt PWD (cd ..)

# Linux File Permissions  

1. `useradd ___`

useradd Bob, Fred, Alice

2. `passwd _____`

passwd Bob #32Railroad

3. Ls /home to check they were added

4. to view directory permissions

![image](https://github.com/InaFricke/SYS-255/assets/112408740/167b8455-2553-40d3-9a79-f8ed42ad6344)

`ls -ld /home/alice`

5.

`mkdir ____-`

to make marketing and management directories

`ls -l / `

to look at the root of the file system and check for directories

![image](https://github.com/InaFricke/SYS-255/assets/112408740/77ed29cb-c828-4751-a918-b4556f3a249d)


6. add marketing and management

`sudo groupadd marketing`
`sudo groupadd management`



7. 

`usermod -aG marketing Bob`

`usermod -aG marketing Fred`

`usermod -aG management Alice`

8. create new file in marketing

`cd /marketing`

to enter the directory I want it in

`touch newproducts.txt`

to create the file

`ls`

to check it has been created

![image](https://github.com/InaFricke/SYS-255/assets/112408740/970056ca-144d-449e-b36b-f70225cb0439)

9. changing access

`chmod uo-rwx newproducts.txt`

`chmod g+rwx newproducts.txt`

`ls -l`

to check 

![image](https://github.com/InaFricke/SYS-255/assets/112408740/18f88435-c387-41bb-8bc2-193a2ffb63f0)

resource: https://www.pluralsight.com/blog/it-ops/linux-file-permissions

I tried to change Fred's permissions and messed up. 

`sudo chown Fred newproducts.txt`
`sudo chmod 660 newproducts.txt`

this did not do what I wanted it to do.

10. Create bobreview.txt

`cd /management`

`touch bobreview.txt`

`sudo chmod uo-rwx bobreview.txt`

`sudo chmod uo-rwx /management`


***

# Day 2

`su - Alice`

![image](https://github.com/InaFricke/SYS-255/assets/112408740/7d542efd-376e-4e9e-9d3e-6aeea0ad6f12)

how is this possible

<img width="440" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/6f4f4c0e-3e23-4450-a3cf-3d8c5e5fe732">


<img width="382" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/20a3e8a4-12e7-4ffd-b0f3-ac3afc537fc2">

***

# Day 3

man chown u or u:g

`chown`

cleaning everything up to try agian
`rmdir Marketing`
`rmdir Management`


***

`su Alice`

`mkdir Management`

`groupadd Management`

`exit`

`usermod -aG management Alice`


***


# Fresh Try

`cd / `

in root `mkdir /management` `mkdir /marketing`

in root `groupadd Management` `groupadd Marketing`

in root `usermod -aG Management Alice` `usermod -aG Marketing Bob` `usermod -aG Marketing Fred`

in root `chgrp management /management` `chgrp marketing /marketing`

in root `chgrp management /management/bobreview.txt`

in root `chown Alice /management/bobreview.txt`

in root `chmod u+rw /management/bobreview.txt `

`ls -la /management`

`chgrp marketing /marketing/newproducts.txt`

`chown Fred /marketing/newproducts.txt`

`chmod u+rw /marketing/newproducts.txt`

`chmod g-w /marketing/newproducts.txt`







