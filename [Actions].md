***
> Actions representation is by bracket `[` `]`, to make sub-actions on command execution.
***
***

## Feedback 

> Use `[` `]` to [Retrieve the Output] of the sub-process   //!wip: or `[<` 

###### Example: 
`adb logcat --pid=[adb shell pidof -s {sPckName}]`
###### or
```
{:}=#adb>
:logcat --pid=[:shell pidof -s {sPckName}]
```
***
***
## Files Dependency
> Use `[` files `]` to make special action on file list

***
### Is it Already build?
***

Compilation time is often **long process** and heavy **resource consumption**

So it's important to detect files that was already compiled, to prevent redoing all the work

Despite how intuitive it's is, we face some problems, that is not so easy to resolve

***
### File modification?
***

##### First compilation, a new object file is created `Fl.o`

> **gcc -c src/Fl.c -o obj/Fl.o**

```mermaid
flowchart LR
    SRC[* Fl.c]
    OUT[(Fl.o)] 
    SRC-- compile --> OUT
```

* `Fl.c` never been compiled or it's modified, in this case it must be compiled as usually

***
##### Othewise, if `Fl.o` already exist:
> **gcc -c src/Fl.c -o obj/Fl.o**

```mermaid
flowchart LR
    SRC[Fl.c]
    OUT[(Fl.o)] 
    SRC-. skip .- OUT
```

* So if Fl.c is not modified, we want to skip (re)compilation

***
#### Wake will skip execution line:

* if it's specified has verification files, when inside bracket `[` `]`

###### Example _(File modification analyses)_:

> **gcc -c src/Fl.c -o `[`obj/Fl.o`]`**

###### or

> **gcc -c src/& -o `[`obj/~.o`]`**

###### This will create a `.temp` file along side the generated file, _(file extension is determined by the module toolchain)_

###### Then when we re-execute the compilation, a additional check will be made with information from `.temp` file _(i.e. did we call the same exact command line?)_

***
### File dependency
***

But if my file depend on another file, and if this one is modified, what happens?

The `.o` file will not be regenerate, so you final binary will contain old version mixed with possibly newer sources files, 
and this can be very confusing with hazard execution

The most simple way to solve this is to clean (or delete) theses temp objects, 
but this not solve compilation time we can save, if a proper detection was made

***
##### Detect dependency

> **gcc -c src/Fl.c -o `[`obj/Fl.o`]`**

```mermaid
flowchart LR
    HEADER[[* Fl.h]]
    SRC[Fl.c]
    OUT[(Fl.o)] 
    SRC -. include .-> HEADER
    SRC-- compile --> OUT
```

* `Fl.h` is modified, in this case `Fl.c` must be recompiled

###### How can we detect that?

Some compiler have special commands to export file dependency list after compilation was made.

This is exactly what we need. First time file is compiled, then check if any of the dependency was modified meanwhile

###### Who manage it?

Well this job is reserved to the current active toolchain configuration, who decide action to made (based on file type) in order to get this list.

So the command remain the same _(wake will manage if command executed or not)_

***
### Extra unwanted files
***
###### Considering linkage command :
**gcc -o App.exe obj/`$`**

> Remainder: `$` will expand all file in all folder & sub-folder in the same command _(e.i. `-o App.exe obj/Fl.o`)_

During development we add/remove sources files. Then in our object folder sometime we got extra files, which can be mistakenly included during the linkage phase. So you can face to multiple definition errors or extra work for linker.

***
### How can we detect extra files, if multiple sources, from different location, build to the same output folder?
***

When a file is build in a verification way:
> **gcc -c src/Fl.c -o `[`obj/Fl.o`]`**   

It will create a `Fl_o.temp` with posix time information of the moment of is execution or is non-execution (in case of skipping)

When a .wake file is launch, it create a new session with is start build time

###### Solution is by explicitly specifying as verification file

**gcc -o App.exe [obj/`$`]**

Then with this simple comparison of the time, it will give the correct list of files to link


***
### [Next section --> {Variables}](https://github.com/Wake-Tools/Wake-Lang/wiki/{Variables})
***