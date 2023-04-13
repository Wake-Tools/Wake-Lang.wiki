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

> (**.wake** set the current working directory to the file location)

###### Example (run build.wake with is own session variable): 
`#build.wake -{mode}=debug`
> Note .wake extension is optional


#### `#`Config(.json)
> Load all nodes variables in current memory


#### `#`Project(.bunnyhat)
> Launch a self expandable project script, this mean with a single file, you can recreate a whole project (with add-on)


#### '#File(.exe/.bat/...)'
> Run any executable or script

***

# Wake Script

Some directives come with wake (as separate executable file)

> note that search path work on this order: current working directory, then wake directory
***

#### Copy 'Source' 'Destination'
Copy a file or all folder files to a destination

###### Example: 
`copy  lib/file.dll bin/`

###### or: 
`copy  lib/file.dll bin/new_name.dll`

###### or: 
`copy "folder to copy/" bin/`

***

#### scan "string" -action 
Take action according to stdin (string is wildcard enabled)

###### Example: 
`adb logcat | scan "*beginning of crash*" -close`

***

***
> Shortcut ref (`:#`)
***
```
compiler:#gcc
>
;Compile prj
compiler: -c {pSrc} -o {pObj}
```
or unnamed ref
```
:#gcc
>
;Compile prj
: -c {pSrc} -o {pObj}
```





