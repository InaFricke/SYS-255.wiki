# Bash Scripting

<img width="474" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/872c3067-0a9e-4adb-b813-3da4617542fc">

`bash -version` version

`which bash ` file path


### Path Environment Variable

`echo $PATH`

The Path Environment Variable is very important.  It tells your Bash interpreter, which directories to scan for applications that match your command. 

<img width="225" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/eb487604-541e-4809-b3cd-2f2e396323e2">

### Enviorment variables

<img width="477" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/2ee2b02f-08a2-48eb-aad2-003f75303317">

https://www.techrepublic.com/article/linux-101-what-are-environment-variables/

### CHange in paths
<img width="342" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/a058eb6a-c22d-4682-9768-669fd48d202e">

root has access to the root bin and ina has more specific paths than root


`Unlike Windows, Linux hidden files are those files that have a leading period (".").  To see these files, enter ls -la`

`Up and down arrows to get back to previous statments`

`cd -` Adding a dash symbol (-) to the cd command returns the shell to the previous working directory

`history` history of commands

# Running a bash script

`Vi info.sh`

<img width="337" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/db6ee753-bf8d-49de-b31e-f99a4b7e5f58">

run `bash info.sh`

<img width="460" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/09c3f2e6-0845-4e7a-bc44-22ddfd8c728e">

`./info.sh` run it directly

### changing the permissions of a script file

`chmod XXX file.sh ; ls -la file.sh
### Parsing script

<img width="226" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/3e32f1e5-ed43-4b1b-836a-b5d636438bd2">

### Pipeling with |

<img width="464" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/df9b217e-4c5d-4c76-843f-aa5140aff942">

### Creating a script

<img width="343" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/8efbe44b-1a49-4edf-9008-c8beec15e443">

### Install tree

`Sudo yum install tree`

<img width="284" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/ee48ba73-cb4d-49db-b76a-269843650649">

### Loop script

`vi loop.sh`

<img width="148" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/2a088b92-bea6-470f-8df1-1703a4bbe4b9">

<img width="97" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/8089a51a-e61e-4f34-87f5-f7080feb7627">

 #### The semicolons in the one-liner are replaced by newlines in the script

### Pingsweeper.sh

<img width="106" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/daffa15b-e5e4-4ead-8fd6-042c8e8ac19d">

switch to -c 1 (c2 was to long)

<img width="104" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/5915202d-d81b-4222-adee-b9f9f281950e">

Output:

<img width="294" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/e3562a40-afa9-4423-b8ed-f9ac94722d6d">

<img width="308" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/d7a4f51e-fb88-4815-a36f-5dcf446e5606">

Source:

https://linuxsecurityblog.com/2019/08/21/write-a-ping-sweeper-in-4-lines-of-bash/

### nslu.sh

`#` used to comment

<img width="209" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/42ab594b-c7a3-49b9-8418-a2ab4e8f8549">


<img width="317" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/c815a6f2-e20f-487e-b2da-e552a421f403">

Seq is a command so it needs the $(a b c ) a is the starting number, b is the increment and c is the ending number. I removed the echo in front of nslookup because it was not running the actual command and just writing out the 4 IPs. 

### psinput.sh

<img width="387" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/27d0e08b-52ca-4574-a4ab-c5975515ac47">

<img width="237" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/e94436a0-801b-47a0-b5e4-354cd2144594">

The screenshot above shows a pingsweeper script that pings twice `-c 2`and asks for the last bracket of the IP you want to ping. `Forth` is the variable I set the value of the answer to. I set `forth` into the `ip` variable.


### Nmap

1. `sudo yum install nmap`

2. `vi nmapinput.sh`

3. good list of Nmap parameter shttps://www.stationx.net/nmap-cheat-sheet/

4. -F is the 

5. 
<img width="437" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/fc55dd68-3ac8-4acd-bd2e-074a220b54d8">

6. 
<img width="512" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/f324dc20-5ef9-4a26-8480-de3140d3fd37">

7.
 I had some trouble getting a definitive answer for nmap command switch parameters.  I believe a quick scan either uses - F or -sV. The screenshot below shows a quick nmap scan (-F) running on my 10.0.5.0/ 24 network. 




















