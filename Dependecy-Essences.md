***
### Is it Already build?
***

Compilation time is often long process and heavy resource consumption

So it's important to detect files that was already compiled, to prevent redoing all the work

Despite how intuitive it's is, we face some problems, that is not so easy to resolve

***
### File modification
***

If we compile Fl.c to Fl.o

So if Fl.c is modified, we skip (re)compilation

#### (wake will skip execution line):

* if it's specified has a verification folder inside `[` `]`

**-c src/Fl.c -o `[`obj/Fl.o`]`**

###### or


**-c src/& -o `[`obj/~.o`]`**


this will create a .d file along side the generated file

then when we re-execute the compilation, a additional check will be made with  information in the `.d` file _(i.e. did we call the same exact command line?)_

***
##### File dependency
***

But if my file depend on another file, and if this one is modified, what happens?

The `.o` file will not be regenerate, so you final binary will contain old version mixed with possibly newer sources files, 
and this can be very confusing with hazard execution

the most simple way to solve this is to clean (or delete) theses temp objects, 
but this not solve compilation time we can save, if a proper detection was made

***
###### Detect dependency
***

```mermaid
graph TD
    HEADER[[* Fl.h]]
    SRC[Fl.c]
    OUT[(Fl.o)] 
    SRC -. include .-> HEADER
    SRC-- compile --> OUT
```

* Fl.h is modified, in this case Fl.c must be recompiled

###### How can we detect that?

Some compiler have special commands to export file dependency list after compilation was made.

This is exactly what we need. First time file is compiled, then we check if any of the dependency was modified meanwhile

###### Who manage it?

Well this job is reserved to the current active toolchain configuration, who decide on which command/action to make (based on file type) in order to get this list.

So the command remain the same as above _(wake will manage if we send the command or not to the compiler)_:

**-c src/Fl.c -o `[`obj/Fl.o`]`**



