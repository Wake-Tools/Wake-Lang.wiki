***
> Directives are program invocations, they start with the hash symbol (`#`)

***
### Directives according to its extension:
***

#### `#`ModuleAlias
> when the directive has no extension, it takes the alias of executables according to active modules

#### `#`File(.w)
> Run a subscript in the same memory session

###### Example (run script.w): 
`#script.w`

#### `#`File(.wake)
> Launch a script in is own memory, so variable set within the script doesn't affect parent scripts

###### Example (run build.wake with is own session variable): 
`#build.wake -{mode}=debug`

> (**.wake** set the current working directory to the file location)

#### '#File(.exe/.bat/...)'
> Run any executable or script

***
### Directives inside argument:
***

> Use `-#` for inside argument execution followed by `(` `)` for it's own sub arguments

###### Example (re-execute the command, waiting for any input): 
`#adb shell pidof -s {pck_name} -#RetryForInput`

###### Example with sub-param (close when receiving a specific input): 
`#gdb app.exe -#Copy(out.exe prj/app.exe)`

###### Ordering doesn't matter, however they are called in order, from left to right (before the main directive)

`#gdb -#Copy(out.exe prj/app.exe) app.exe`

***
### Directives feedback:
***

> Use `[#` `]` for retrieving output of the sub-process

###### Example: 
`#adb logcat --pid=[#adb shell pidof -s {sPckName}]`

###### or (if adb is the active directive) 
`logcat --pid=[# shell pidof -s {sPckName}]`

***
### Directives feedback as input (Connect 2 application):
***

> Use `[<` `]` for retrieving output of the sub-process

###### Example: 
`#ndk-stack -sym {abi} [<adb logcat -b crash -v time -d ]`

###### or (if adb is the active directive) 

`#ndk-stack -sym {abi} [< logcat -b crash -v time -d ]`

***

> In input mode square bracket location doesn't matter

###### Example: 
`#View[<adb logcat] -CloseOn "*beginning of crash*"`

***
### Build-in directives :
***
> note that search path work on this order: current working directory, then wake directives

#### #Copy 'Source' 'Destination'
Copy a file or all folder files to a destination

###### Example: 
`#Copy lib/file.dll bin/`

###### or: 
`#Copy lib/file.dll bin/new_name.dll`

###### or: 
`#Copy "folder to copy/" bin/`

***

### [Next section --> Dependecy-Essences](https://github.com/Wake-Tools/Wake-Lang/wiki/Dependecy-Essences)

***