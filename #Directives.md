***
> Directives are script invocations, they start with the hash symbol (`#`)
***

### `#` mean that a script or process may expend commands

> Directive lookup is by all active modules alias, if no alias found, it takes program executable from local files (based on working directoy)
> If no directive specified, last used main directive is taken


#### `#`Script(.w)
> Run a subscript in the same memory session (expand all line in current script)

###### Example (run script.w): 
`#script.w`
> Note .w extension is optional

#### `#`Script(.wake)
> Launch a script in is own memory session, so variables set within the script doesn't affect parent scripts (expand all line in current script)

#### `#`Config(.json)
> Load all nodes variables in current memory


###### Example (run build.wake with is own session variable): 
`#build.wake -{mode}=debug`
> Note .wake extension is optional

> (**.wake** set the current working directory to the file location)

#### '#File(.exe/.bat/...)'
> Run any executable or script

***
## Method call


> Use `-#` for inside argument execution followed by `(` `)` for it's own sub arguments

###### Example with sub-param 
`gdb app.exe -Copy(out.exe prj/app.exe)`

###### Ordering doesn't matter, however they are called in order, from left to right (before the main directive)

`gdb -Copy(out.exe prj/app.exe) app.exe`

***
## Feedback [Retrieve the output]

> Use `[` `]` for retrieving output of the sub-process

###### Example: 
`#adb logcat --pid=[adb shell pidof -s {sPckName}]`

***

# Wake Script

Some directives come with wake (as separate executable file)

> note that search path work on this order: current working directory, then wake directory
***

#### #Copy 'Source' 'Destination'
Copy a file or all folder files to a destination

###### Example: 
`Copy lib/file.dll bin/`

###### or: 
`Copy lib/file.dll bin/new_name.dll`

###### or: 
`Copy "folder to copy/" bin/`

***

#### #View -action "string"
Take action according to stdin (string is wildcard enabled)

action list:
* `CloseOn` Close Viewed app if string match on input line

###### Example: 
`View[<adb logcat] -CloseOn "*beginning of crash*"`

***

***
