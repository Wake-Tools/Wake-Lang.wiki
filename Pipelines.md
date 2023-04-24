Wake can make Input Pipes and Filters

## Pipe `<`

> command1 `<` command2 `<` command3

This usually connect stdout to stdin, so we create a pipeline

```mermaid
flowchart LR
    SOURCE[Source]
    FILTER[Filter] 
    ACTION[Action]
SOURCE-- pipe --> FILTER
FILTER-- pipe --> ACTION
```

###### Example filter file content, before sending output to console:

```
cat file < filter < console

console < filter < cat file
```

## Fork pipe `-<`


```mermaid
flowchart LR
    SOURCE[Source]
    FORK([fork])
    FILTER[Filter] 
    ACTION[Action]
    ACTION2[Action]
SOURCE-- pipe --> FORK
FORK-- pipe --> FILTER
FILTER-- pipe --> ACTION
FORK-- pipe --> ACTION2
```

###### Duplicate stdout to 2 branch pipe
```
cat file -< console
         -< error_manager
```

###### For sub-fork-pipe, use `(` ')'

```
cat file -< console
         -<(filter -< action
                   -< error_manager
           )
         -< GUI
```


## Tag

Wake use Tag for **Stream Synchronicity** instead of stream redirection to guaranteed consistent output (as for unix `2>1`)

Each line stream contain tags which specifies categories, so next chained process can perform actions according to tag

###### Stdout tags (inside `[` `]`) 


```mermaid
flowchart LR
    PIPE[stdout]
PIPE-- "[Data]" --> 01010
PIPE-- "[Pass]" --> sucess
PIPE-- "[Warn]" --> syntax
PIPE-- "[Error]" --> none
```

##### Example of output
```
[P]: f1 completed
[P]: f2 completed
[W]: f3 ignored
[E]: f4 wrong format
```

## Process filter with tag

> (output warnings and error)
```
wake[Warn|Error] -c file
```


***
### [Next section --> [Actions]](https://github.com/Wake-Tools/Wake-Lang/wiki/[Actions])
*** 