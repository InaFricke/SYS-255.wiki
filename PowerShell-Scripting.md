### Logging in

you can log in through command prompt by entering `powershell`

<img width="234" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/b1163deb-7d17-497a-b74e-33c5d8568bc4">

### Paths, shortcuts, command completion and history

The Powershell designers have created "aliases" so that commands like ls, pwd, cd ~, history will all work on windows. Powershell is an object-oriented scripting language.  To access the path string from the environment object, note the first command in the illustration.

`write-host $env:Path`

`cd ~ ; pwd`

`history`

<img width="236" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/fd627c75-4eda-4414-9d35-7600f64a188b">

### Looping

The following code sequence shows assignment of the $env:Path string to the $mypath variable, followed by the conversion of that path to an [array] using the [split] operator.  Once we have the array, we loop through it using the [Foreach] method.

https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_foreach?view=powershell-7.3&viewFallbackFrom=powershell-7.1

`foreach` a language command you can use to traverse all the items in a collection of items.

https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_split?view=powershell-7.3&viewFallbackFrom=powershell-7.1

`split` use the Split operator to split one or more strings into substrings.

https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-arrays?view=powershell-7.3&viewFallbackFrom=powershell-7.1

`array` An array is a data structure that serves as a collection of multiple items. You can iterate over the array or access individual items using an index. The array is created as a sequential chunk of memory where each value is stored right next to the other.

<img width="487" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/bb6d0595-1973-4937-8242-f25a3c2318f8">

### Aliasing and Get-ChildItem

The following screenshot further illustrates the object-oriented nature of Powershell.   The legacy dir and ls commands really point to a Powershell "cmdlet" called Get-ChildItem.  If the object contains other objects, it can be enumerated.

<img width="360" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/3024c038-9505-43f0-b922-baad6577f108">

#### grep alias
<img width="269" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/942a6cac-fb1f-48d8-9b0b-e4801c291d49">

### Creating a Script

Take the list of servers (servers.txt), and Powershell file(servers.ps1), you may wish to have windows explorer show file extensions.You will notice right away when executing the script via ./servers.ps1 that there is an error.  You have to configure windows to allow Powershell scripting.


.\file.txt .\file.ps1

<img width="554" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/2fac36ea-2e0d-4493-80fd-de047f191469">

<img width="541" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/aea6dde9-b73c-4000-ad9d-12a97655b7a1">

The Set-Execution-Context command shown above allows current users to run local scripts and digitally signed remote scripts.  This is analogous to chmod +x  on Linux for all the user's Powershell scripts.

<img width="286" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/0225a082-3c69-4f2e-82af-caed8caea870">

### Parameters

The script, as created, has a flaw in that the path and file name of the servers.txt file are "hard-coded", as opposed to being dynamically passed in as a parameter.  Take a look at the following program, and then extend servers.ps1 to accept a file path as a parameter.

<img width="402" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/146dd1e4-b685-4199-aa6c-ec59e92f0d7e">

<img width="464" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/bfb54a58-1c16-4b11-8d60-c823c9bab235">

### Remote Powershell

Move over to your AD Server (Windows Server) and open up a Powershell prompt.  Though Windows does not natively support SSH for remote access, Powershell can be invoked remotely using PSSession.  Refer to the following screenshot.


<img width="499" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/bdbc03ca-81f3-47f7-998c-bdad20a05f2e">


The following command shows how one can just launch a command remotely without having an interactive session. 

<img width="499" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/15169189-a109-4db6-8a30-5ca0c505a6b1">

### Using Powershell on AD, figure out how to add a single user to Active Directory, and then how to add that user to a domain group that you create.

https://blog.netwrix.com/2018/06/07/how-to-create-new-active-directory-users-with-powershell/

https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adgroup?view=windowsserver2022-ps

https://stackoverflow.com/questions/5072996/how-to-get-all-groups-that-a-user-is-a-member-of
 
`New-ADUser "Shawn S"`

`Get-ADUser "Shawn S"`

`New-ADGroup "Sleuths"`

`Get-ADGroup "Sleuths"`

`Add-ADGroupMember -Identity "Sleuths" -Members "Shawn S"`

`Get-ADGroupMember "Sleuths"`

### PS-Remoting Fail / Solution

1. The following command needs to be run on both computers. On the workstation log into Powershell as an administrator.

<img width="267" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/28d997c0-f8e0-4a6a-9de6-73a732452185">

<img width="389" alt="image" src="https://github.com/InaFricke/SYS-255/assets/112408740/77b8851f-1c15-4c4e-a92d-4544adbc0b49">


https://stackoverflow.com/questions/42384177/allowing-winrm-in-the-windows-firewall

