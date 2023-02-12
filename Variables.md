***
# Using Vars

You can define and use variables inside commands or modules

They are always inside bracket '{' '}'

Variables are nodes, using **JSON specification**

Some build-in vars are accessible under `wk` node like `{wk.platform}`


###### Example: 
`-c src.cpp -o obj/{wk.platform}/`


You can set a variable using: 
`-{YourVar}="Value"`

You can set a variable only if is never assigned with colon `:`
`-{YourVar}:="If_Not_Defined"`



## Form

Variables **require** prefix followed by any uppercase letter

Usual variables prefix:

Prefix| Description | Example
--- | --- | ---
**s** | String | -{sName} = "Bob"
**p** | Path | -{pExe} = "C:/Project/"
**n** | Number | -{nTotal} = 5
**b** | Boolean | -{bIsBool} = true
**a** | Array | -{aObj} = [obj1.cpp, obj2.cpp, ...]
**w** | Wide ('/' separator) | -{wLib_GZE} = VLiance/GZE/v1.0

_Note: There is no real check behind this, this is just for a conventional way_

***
# Built-in Vars List

Variable beginning with '_' have internal use by Cwc and have default value. You can also redefine these variables.

***
#### _wToolchain : ([Server]/Author/Name[Type]/[Version])
Download & Set current Toolchain
* Default Server: Github[/releases]
###### Example: 
`-#Run Build.cwc -{_wToolchain}= VLianceTool/WebRT`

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