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





