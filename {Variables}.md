***
> Variables representation is inside bracket `{` `}`. They are extracted on command execution.

***
# Using Vars

You can define and use variables inside commands or modules. 

They can be recursive `{{var_from_var}}`

Variables are **nodes**, using **JSON representation** : `{root.element[5].data}`

Some build-in vars are accessible under `wk` node, like `{wk.platform}`


###### Example reading var: 
`-c src/& -o obj/{wk.platform}/~`

> Prevents object collision by creating specific folders, (depend on active module)

```mermaid
graph TD
    A(obj/)
    A -->|LibRT| B(Windows/)
    A -->|ElfRT| F(Linux/)
    A -->|WebRT| D(Web_Emsc/)
    A -->|DroidRT| E(Android/)
```

***

You can set a variable using:

`-{YourVar}="Value"`

> _Setting vars always begin with `-`_

You can set a variable in case it has never been assigned, using the colon `:`

`-{YourVar}:="Set_If_Not_Defined"`

***
***
## The _`wk` node:_
***
#### {wk.module.(server)[Author/Name]}
Active/Get Modules

###### Example: 
`-{wk.module.github[wkToolchain/WebRT]}= true`

###### or by version

`-{wk.module.github[wkToolchain/WebRT]}= 4.4<#<8.5`

> _Version always use left `<` and `#`_

***
#### {wk.platform}
Get/Set the target Plateform name 
> _Windows / Linux / Web_Emsc / Android / IOS / ..._
* _Using the above example, the module WebRT set the {wk.platform} to "Web_Emsc"_

###### Example: 
`-c src/& -o obj/{wk.platform}/~`

***
#### {wk.opt}
Get/Set the target Optimization Level

> Debug / O2 / O3 / Os / Oz

* _Indicate to the toolchain which level of optimization we want_

###### Example: 
`-{wk.opt}=O2 > -c src/& -o obj/{wk.platform}_{wk.opt}/~`
***

#### {wk.workdir}
Get/Set the Current working directory

***

***

### [Next section --> Directives](https://github.com/Wake-Tools/Wake-Lang/wiki/Directives)

***