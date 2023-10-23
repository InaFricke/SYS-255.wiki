### Check to make sure all machines are on the same time zone

### FS01 Requirements

● hostname = FS01-ina

● Domain = inadomain.local (FQDN = fs01-ina.inadomain.local)

● IP = 10.0.5.8

● Gateway & DNS IP’s

● Join the server to your AD domain, after new OS is configured as previous OS’s

● Connect to new server from ad02 using RSAT and add the File Services Role

● Create a security group

### Steps

1. Set network adapter to LAN-ina.fricke

2. Power on

3. Set local admin PW: 32Railroad

### Network Settings (IP)

1. set a static IP because it is an important service

2. `sconfig`

3. select 8 "Network Settings"

4. select 1 "set network adapter address", enter 1 

5. select 1 again, enter `s` for static IP

6. enter ip `10.0.5.8` (255.255.255.0)

7. `Default gateway 10.0.5.2`

8. Select 2 to set prefered DNS `10.0.5.6`

9. select 4 to return to main

10. select 2 to change the name of the computer `FS01-INA`

11. Restart the computer to secure the name change

12. Enter 1 to add the domain 

13. `ina`

14. `ina.fricke-adm` , `34Railroad` 

15. hit `esc` a few times and log in as the domain adm 

`ina.fricke-adm`

`34Railroad`

### Deliverable/ Check point

`sconfig`

![image](https://github.com/InaFricke/SYS-255/assets/112408740/d073f610-2d20-43ed-9cd5-698a919eb2cc)

### Use RSAT to Manage FS01 via AD02

1. log in to AD as named admin user 
`ina.fricke-adm`
`34Railroad`

2. Tools

3. Add roles and features

4. Default up to Features

![image](https://github.com/InaFricke/SYS-255/assets/112408740/6b1c95a4-d478-4434-ba5c-6ae7217fdbdf)

5. complete the install

6. Right click `all servers` then select `add servers`

7. under NAME (CN) enter `FS01` find now 

![image](https://github.com/InaFricke/SYS-255/assets/112408740/073dcf0d-6d4c-4cc5-8da6-e017c749e28c)

make sure the computer field populates, add it

![image](https://github.com/InaFricke/SYS-255/assets/112408740/8da9ab38-cc35-456b-8e52-c91e9963260a)

### OU Structure

1. Tools > AD Users and computers > ina.local > right click add new OU named SYS-255

2. Add OU inside SYS-255 folder for `users`, `computers`, `groups`

3. Add `Sales-Users` group in the Groups OU
![image](https://github.com/InaFricke/SYS-255/assets/112408740/1a747bf9-dc5d-4cb0-a8f3-6353e7c104b8)

4. Add Alice and Bob (add Alice to the group we just created Groups > Sales- Users> members > add) (PW: 32Railroad)

### Use RSAT to add to FS01 and create a Sales Users share

![image](https://github.com/InaFricke/SYS-255/assets/112408740/fb3dfad5-3c1f-4287-84c5-fd2a8dc18552)

1. right click FS01 > add roles and features

2. Run the following Net Shell (netsh) command on fs01 to open the firewall for managing
the File Server

`netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes`

`if successful Updated 8 rule(s) Ok.`

3. to check select (dashboard > File and storage services > right click on FS01 and select File Server Resource Manager)

4. Go to file and storage services in the server manager > select shares > right click `New share...`

6. Choose the SMB Quick Share option.

7. Choose the fs01 server, and leave the Select by volume options alone.

<img width="662" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/9e5417ff-fdde-45df-98f1-84b449f16483">

8. Name it `Sale` save the paths

<img width="148" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/f2abedfe-eca4-4e56-985b-497c934c549a">

9. Within the wizard alter the permissions

<img width="435" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/6d7589a8-d96b-45bb-a6e3-3ca9c4a2404b">

### Check Alice's access by typing `\\FS01-INA\Sale`
Check Alice
<img width="342" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/7b02b94f-43c5-46ed-8be3-237f2e38fe5e">

Check Bob
<img width="636" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/8c6aaf42-76ef-4d35-a35a-781e2ca54450">

### Create a Group Policy to Map the S:\ drive to the \\FS01\Sales share for all users in the the Sales-Users group, and then document this process in your tech-journal.

1. And in the windows, active directory, navigate to tools > Group policy management > Then under the ina dot local domain. right click and Select `create Create a new group policy object in this domain and link it here...`.

Confirm that it is link enabled.

2. Under the newly created GPO Insecurity filtering add the `Sales-Users group`. Remove all others I added admin access as a precaution.

3. Once created, right click and select edit.

<img width="637" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/75762001-4a38-4f42-a822-9195d3b10861">

4. Click User configuration > Preferences > window settings > Right click on Drive Maps > New > Mapped Drives. 
<img width="467" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/abdc2395-9b53-4fb4-83b7-11cc987d1457">

5. 
<img width="298" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/17f60038-57fd-470b-a03f-6dac0884c9e7">
Labled SaleShare


https://www.windows-active-directory.com/how-to-map-network-drives-with-group-policy.html

https://activedirectorypro.com/map-network-drives-with-group-policy/

# Attempt 2

1. 
<img width="456" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/c6f318a6-f62b-43de-9b90-f12759d84d75">

within the SYS255 folder create a GPO titled Sales Mapped Drive

2. Security filtering

add Sales-Users

remove all others

3. 
<img width="658" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/6c5ebc4f-8511-4751-a613-1bfc88545bc3">

***


# Attempt 3

1. 
<img width="510" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/a875ec27-f9db-4d14-b98c-062c5e2a56b0">

within the users OU

2. Within new drive properties

Set Action to create

Set the drive path to 

<img width="307" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/422b8199-dbb3-40f2-b9ac-6d1b11a2df3d">

<img width="452" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/ad400b59-81a4-435c-acf7-0ceb70cab564">

<img width="301" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/01a50329-bceb-4220-bbd2-4fb75745e7f8">


## Fix APIPA addressing

I added a second network adapter and forgot to delete it


