***
***
***
# Directives are removed by design (for simplicity)
***
***
***

Directives are special commands inside argument, they begin with the hash symbol (#)
### List of directives:

***
#### #Run 'File.(.w/.exe/...)'
Run a subscript

###### Example: 
`-#Run script.w`

***
#### #Launch 'File.(.wake/.w)'
Launch will run script in is own memory, so variable set within the script will not affect parent scripts

###### Example: 
`-#Launch build.wake`

***

#### #Copy 'Source' 'Destination'
Copy a file or all folder files to a destination

###### Example: 
`-#Copy obj/file.dll bin/`

***

### [Next section --> Dependecy-Essences](https://github.com/Wake-Tools/Wake-Lang/wiki/Dependecy-Essences)

***