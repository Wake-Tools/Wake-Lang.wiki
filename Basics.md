### Consider these files

```mermaid
flowchart LR
    SRC1[Src1.cpp]
    SRC2[Src2.cpp]
    OUT1[(Src1.o)] 
    OUT2[(Src2.o)]
    APP[(App.exe)]
    SRC1-- build --> OUT1
    SRC2-- build --> OUT2
OUT1 -- link--> APP
OUT2 -- link--> APP
```

***
### Commands
***


`|` : Allows you to send commands simultaneously _(in parallel)_

`>`: To make sequences, when it's necessary to wait for completion

Then we can do something like **"build `|` build `>` Link"**

###### Example _(C++ compilation)_:

 **gcc -c Src1.cpp -o Src1.o `|` gcc -c Src2.cpp -o Src2.o `>` gcc -o App.exe Src1.o Src2.o**



***
### Entity Commands
***

Add `+`: To execute an entity from a json memory file. JSON wil be loaded to wake, and then execute the process related.
Note only one process can be associate to a memory.

required nodes are

```
"wake.process":"path"
"wake.environment":"path"
```

###### Example load a **unique** entity:

 **`+`graph1.entity -f exp**

***
### Expanding Commands
***

In addition, special identifier expanding multiple files

`&`: To create multiple simultaneous command from a reference  _(take all matching files and expand it to **multiple commands**)_

`~`: To paste the reference _(without extension)_

###### Example _(compile multiple files)_:

 **gcc -c  `&`.cpp -o `~`.o**

###### Expand to:

**gcc -c Src1.cpp -o Src1.o `|` gcc -c Src2.cpp -o Src2.o**

***
### Expanding files
***
`$`: To expand files _(take all matching files and expand in the **same command**)_

###### Example _(linking)_:

**gcc -o App.exe `$`.o**

###### Expand to:

**gcc -o App.exe Src1.o Src2.o**

***
### Examples
***

###### Full application build

 **gcc -c &.cpp -o ~.o `>` gcc -o App.exe $.o**

###### By folder

 **gcc -c src/& -o obj/~.o `>` gcc -o App.exe obj/$**

***

***
### Notes
***

Add parenthesis to perform sequential things in parallel

###### Example _(C++ compilation)_:

 **gcc -c Src1.cpp -o Src1.o `|` `(`copy rc/config.h cfg.h  `>` gcc -c Src2.cpp -o Src2.o`)` `>` gcc -o App.exe Src1.o Src2.o**

***

Add parenthesis to send args as method, high level special char will not be parsed: > | -<

###### Example _(C++ compilation)_:

 **gcc(-c Src1.cpp -o Src1.o > file) `>` gcc(-o App.exe Src1.o Src2.o)**

***

Add ' followed by parenthesis to not parse variables, special char will not be parsed: > | @ & ~ $ {}

###### Example _(C++ compilation)_:

 **gcc'(-c Src1.cpp -o Src1.o > file) `>` gcc'(-o App.exe Src1.o Src2.o > file)**




***
### [Next section --> Pipelines](https://github.com/Wake-Tools/Wake-Lang/wiki/Pipelines)
***
