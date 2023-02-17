***
Directives are program invocations, they start with the hash symbol (`#`)
***

### List of directives:

***

#### Directives according to its extension:

***
#### '#File'
Use module alias (
> when the directive has no extension, it takes the current active module's executable

#### '#File(.w)'
Run a subscript in the same memory session

#### '#File(.wake)'
Launch a script in is own memory, so variable set within the script will not affect parent scripts

> .wake make the current working directory along side the file

#### '#File(.exe/.bat/...)'
Run any executable
***

###### Example: 
`-#Run script.w`



***
Some directives come with wake (as separate executable file), here there are:
***
> note that search path work on this order: current working directory, then the Wake directory

#### #Copy 'Source' 'Destination'
Copy a file or all folder files to a destination

###### Example: 
`#Copy obj/file.dll bin/`
***

### [Next section --> Dependecy-Essences](https://github.com/Wake-Tools/Wake-Lang/wiki/Dependecy-Essences)

***