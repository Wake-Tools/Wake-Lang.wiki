***
### Is Already build?
***

Compilation time is often long process, and heavy resource consumption

So it's important to detect files that was already compiled, to prevent redoing the work

Despite how intuitive it's is, we face some problems that is not so easy to resolve

***
### File modification
***

If we compile Fl.c to Fl.o

So if Fl.c is modified, we skip compilation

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

the most simple way to solve this is to clean (or delete) theses temp object, 
but this not solve compilation time we can save if a proper detection was made

***
###### Detect dependency
***

```mermaid
graph TD

    HEADER[[Fl.h]]
    SRC{{Fl.c}}
    OUT[(Fl.o)] 

    SRC -. include .-> HEADER
    SRC-- compile --> OUT
```


