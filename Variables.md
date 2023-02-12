***
# Using Vars

You can define and use variables inside commands or modules

They are always inside bracket `{` `}`

Variables are **nodes**, using **JSON specification**

Some build-in vars are accessible under `wk` node like `{wk.platform}`


###### Example: 
`-c src.cpp -o obj/{wk.platform}/`

***

You can set a variable using: 

`-{YourVar}="Value"`

You can set a variable in case it has never been assigned, using the colon `:`

`-{YourVar}:="Set_If_Not_Defined"`

***
# Built-in Vars List `wk` node


***
#### {wk.module.(server)[Author/Name]}: 
Download & Set Toolchains
* gh is a subnode for the server ()

###### Example: 
`-{wk.module.gh[wkToolchain/WebRT]}=true

###### or

`-{wk.module.gh[wkToolchain/WebRT].version}=4.4<v<8.5


***
#### _sPlatform : (Windows/Linux/Web_Emsc/Android/IOS/...)
Plateform name

***

#### _sOpt : (Debug/O2/O3/OS)
Optimisation Level

***
#### _pOutput: (Path)
Current output directory

***
#### _pOutput_Bin: (Path)
Current output binary directory

***
#### _pProject: (Path)
Current working directory

***
#### _pModule: (Path)
Current module directory (Lib or Toolchain)

***