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


`||` : Allows you to send commands simultaneously _(in parallel)_

`>`: To make sequences, when it's necessary to wait for completion

Then we can do something like **"build `||` build `>` Link"**

###### Example _(C++ compilation)_:

 **-c Src1.cpp -o Src1.o `||` -c Src2.cpp -o Src2.o `>` -o App.exe Src1.o Src2.o**

***
### Expanding Commands
***

In addition, special identifier expanding multiple files

`&`: To create multiple simultaneous command from a reference  _(take all matching files and expand it to **multiple commands**)_

`~`: To paste the reference _(without extension)_

###### Example _(compile multiple files)_:

 **-c  `&`.cpp -o `~`.o**

###### Expand to:

**-c Src1.cpp -o Src1.o `||` -c Src2.cpp -o Src2.o**

***
### Expanding files
***
`$`: To expand files _(take all matching files and expand in the **same command**)_

###### Example _(linking)_:

**-o App.exe `$`.o**

###### Expand to:

**-o App.exe Src1.o Src2.o**

***
### Examples
***

###### Full application build

 **-c &.cpp -o ~.o `>` -o App.exe $.o**

###### By folder

 **-c src/& -o obj/~.o `>` -o App.exe obj/$**

***

### [Next section --> {Variables}](https://github.com/Wake-Tools/Wake-Lang/wiki/{Variables})

***
