# Linux Automation

### Initial set up

10.0.5.70 (hostname: clone1)

10.0.5.71 (hostname: clone2)

10.0.5.72 (hostname: clone3)

<html>
<body>
<!--StartFragment-->
Required | Fill in
-- | --
IP Address and Netmask | 10.0.5.?/24
Gateway | 10.0.5.2
DNS | 10.0.5.6
Search Domain | ina.local

<!--EndFragment-->
</body>
</html>

Follow the steps in Blog-01 lab instructions.

1. Switch from WAN to LAN
2. `systemctl restart network`
3. `useradd ina`
4. `passwd ina` (pass)
5. `usermod -aG wheel ina`
6. add A records and check "Create associated PTR"
<img width="393" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/ec906885-6eda-45c5-addc-d0376c4472eb">

Check to make sure they work.

`whoami; hostname; hostname -i; nslookup ad02-ina | grep -i name; ping -c1 ad02-ina | grep "packets transmitted"`

### PSSH

on clone1 install 

pssh

epel-release (


1. `sudo yum install epel-release`

We are going to use a different authentication technique for SSH.  We will create an [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) public and private key-pair, with the private key protected by a passphrase.  Make sure to use the default key names (id_rsa.pub and id_rsa).

<img width="544" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/25c7ca55-fc6f-423a-89b0-344b0f87196c">

`ssh ina@clone1`

`ssh-keygen`

PW `Roxirules`

Push the public component of this keypair (id_rsa.pub) to our accounts on clone2 and clone3.

logged in as clone1

`ls -l .ssh/`

`ssh-copy-id ina@clone2`

<img width="529" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/a9f8a174-a09f-4c69-9589-64106ee0889d">

#  ssh-agent

passwordless  `loaded the ssh-agent and private key`

Far too many administrators create ssh keys that are not protected by a passphrase.  This is analogous to leaving the keys to your Porsche laying around.  They do this because they still need to type in a passphrase to unlock the keys if they are so protected.  We will balance the security provided with a passphrase against the convenience of a totally passwordless solution by "caching" the passphrase in memory for an hour using the ssh-agent program.

The following screenshot shows how to load the ssh-agent if it is not already loaded (note the rarely used back-ticks, above Tab) followed by adding the private key for 1 hour.  The subsequent ssh into clone3 does not prompt for a password.  Logout of clone3 with exit and login to clone2.

![image](https://github.com/InaFricke/SYS-255/assets/112408740/5e46fab4-cfe6-4084-a8a5-a9231701aa13)


`eval `ssh-agent``

`ssh-add -t 1h`

`PW`

### /etc/sudoers

`sudo nano /etc/sudoers`

delete the `#`

![image](https://github.com/InaFricke/SYS-255/assets/112408740/893eb844-1dda-480e-8d11-5de3d6adafc6)

![image](https://github.com/InaFricke/SYS-255/assets/112408740/e992dd9e-717b-4893-9967-25baeb333264)

### PSSH

run key 

1. `sudo yum install pssh`

sudo is important

2. `vim host_file.txt`

ina@10.0.5.71

ina@10.0.5.72

Helpfull: https://www.golinuxcloud.com/pssh-commands-parallel-ssh-linux-examples/#1_Pass_list_of_hosts_using_a_file

![image](https://github.com/InaFricke/SYS-255/assets/112408740/d29f1207-0005-4553-b797-6583494e7b38)

`-i` inline displaying inline standard output & errors as each host completes

![image](https://github.com/InaFricke/SYS-255/assets/112408740/1fd5b505-6b6e-4bff-8d3d-b625ba0c5cae)


`pssh -i -h host_file.txt sudo yum install tree`

![image](https://github.com/InaFricke/SYS-255/assets/112408740/5c53b4f2-e48b-4fb3-ab52-96a73e718737)

`pssh -i -h host_file.txt command`

### Ansible

Install the ansible package using yum on just clone1.  Once installed, conduct the following test that walks through all hosts in your hosts file, and runs a module called ping against them. 

1. `sudo yum install ansible`

2. `ansible all -i host_file.txt -m ping`

3. 
![image](https://github.com/InaFricke/SYS-255/assets/112408740/0fb6b57c-a86f-43a0-af7b-7972917f7449)

## Ansible and sudo

the /etc/passwd file is readable by everyone and the /etc/shadow file (which contains hashed passwords) is only readable by root.  Notice the success on tailing the /etc/passwd file and subsequent failure on /etc/shadow.  This is resolved by telling Ansible that the user associated with the ssh public key at the other end of the connection is a sudoer user (-b).

1. `ansible all -i host_file.txt -a "tail -n 1 /etc/passwd`

2. `ansible all -i host_file.txt -a "tail -n 1 /etc/shadow`

3. `ansible all -b -i host_file.txt -a "tail -n 1 /etc/shadow`

![image](https://github.com/InaFricke/SYS-255/assets/112408740/767c928d-ef64-4cd7-a375-3f34947e1d96)

### Add port to firewall using ansible

1. `ansible all -b -i host_file.txt -a "firewall-cmd --add-port=3333/tcp "`


2. `ansible all -b -i host_file.txt -a "firewall-cmd --list-all"`

![image](https://github.com/InaFricke/SYS-255/assets/112408740/d0860988-f59c-4f31-9ee3-f77b1c634307)


## The Ansible Playbook

1. On clone01, create a directory called “Nginx”

`mkdir Nginx`

2. Within that directory wget the following file

`cd Nginx`

`wget rb.gy/qqo51t`

`vi qqo51t`

![image](https://github.com/InaFricke/SYS-255/assets/112408740/4d5d8990-31ec-4b64-b696-aa997e75e9f1)


3. `vi index.txt`

4. 
![image](https://github.com/InaFricke/SYS-255/assets/112408740/c6d8fc0a-820a-4ef8-abdd-4eb28bee2b4c)

5. 
![image](https://github.com/InaFricke/SYS-255/assets/112408740/19aec201-356c-4998-bda9-40037f5381ae)

6. 
![image](https://github.com/InaFricke/SYS-255/assets/112408740/2dbc0b44-edbb-49d2-b84a-5dbbc499ef1a)



https://free-url-shortener.rb.gy/
