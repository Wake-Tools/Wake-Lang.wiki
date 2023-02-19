***
> Directives are program invocations, they start with the hash symbol (`#`)
***

## Main Directive:

The main directive is always on the beginning of a command

###### Example (invoking gcc): 
`#gcc -c main.c`


#### `#`ModuleAlias
> Directive lookup is first by active modules alias, then if no alias found, it takes program executable from local files (based on working directoy)

If no directive is specified, it'will take the default directive according to the first activated module (per session)

###### Example (gcc as default directive of the active module): 
`-c main.c`

###### equivalent

`# -c main.c`

## Directives and extension:

#### `#`File(.w)
> Run a subscript in the same memory session

###### Example (run script.w): 
`#script.w`

#### `#`File(.wake)
> Launch a script in is own memory session, so variables set within the script doesn't affect parent scripts

###### Example (run build.wake with is own session variable): 
`#build.wake -{mode}=debug`

> (**.wake** set the current working directory to the file location)

#### '#File(.exe/.bat/...)'
> Run any executable or script

***
## Directives inside argument (Method call):


> Use `-#` for inside argument execution followed by `(` `)` for it's own sub arguments

###### Example with sub-param (close when receiving a specific input): 
`#gdb app.exe -#Copy(out.exe prj/app.exe)`

###### Ordering doesn't matter, however they are called in order, from left to right (before the main directive)

`#gdb -#Copy(out.exe prj/app.exe) app.exe`

***
## Directives feedback [#Retrieve the output]:


> Use `[#` `]` for retrieving output of the sub-process

###### Example: 
`#adb logcat --pid=[#adb shell pidof -s {sPckName}]`

###### or (if adb is the active directive) 
`logcat --pid=[# shell pidof -s {sPckName}]`

***
## Directives feedback as input [<Connect 2 apps]:


> Use `[<` `]` for retrieving output of the sub-process

###### Example: 
`#ndk-stack -sym {abi} [<adb logcat]`

###### or (if adb is the active directive) 

`#ndk-stack -sym {abi} [< logcat]`

***

> In input mode square bracket location doesn't matter, but it need to be after one directive. _*In case of multiple input to one directive, only the first one is considered_

###### Example: 
`#View[<adb logcat] -CloseOn "*beginning of crash*"`

###### Example (recursive): 
`#View[<View[<adb logcat]] -CloseOn "*beginning of crash*"`


***
***
# Wake directives

Some directives come with wake (as separate executable file)

> note that search path work on this order: current working directory, then wake directory
***

#### #Copy 'Source' 'Destination'
Copy a file or all folder files to a destination

###### Example: 
`#Copy lib/file.dll bin/`

###### or: 
`#Copy lib/file.dll bin/new_name.dll`

###### or: 
`#Copy "folder to copy/" bin/`

***

#### #View -action "string"
Take action according to stdin (string is wildcard enabled)

action list:
* `CloseOn` Close Viewed app if string match on input line

###### Example: 
`#View[<adb logcat] -CloseOn "*beginning of crash*"`

***

***
