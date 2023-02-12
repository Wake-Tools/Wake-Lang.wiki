Directives are special commands inside argument, they begin with the hash symbol (#)
### List of directives:

***
#### #Run 'File.(.w/.exe/...)'
Run a subscript

###### Example: 
`-#Run "script.w"`

***
#### #Launch 'File.(wake)'
Launch a wake file, launch will run script in is own memory

###### Example: 
`-#Launch "build.wake"`

***

#### #Copy 'Source' 'Destination'
Copy a file or all folder files to a destination

###### Example: 
`-#Copy "obj/file.dll" "bin/"`