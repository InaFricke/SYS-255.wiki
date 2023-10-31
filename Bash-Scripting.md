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

 #### the semicolons in the one liner are replaced by newlines in the script



















