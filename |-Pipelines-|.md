Wake use the Pipes and Filters unix style.

## Pipe `|`

> command1 `|` command2 `|` command3

This usually connect std to stdout, so we create a pipeline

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
cat file | filter | console
```

## T pipe `-|`

###### Duplicate stdout to 2 branch pipe
```
gcc -c file -| console
            -| error_manager
```

###### Each level of sub-pipe take an extra `-`

```
gcc -c file -| console
            -| filter --| action
                      --| error_manager
            -| GUI
```

## Tag

Wake use Tag for **Stream Synchronicity** instead of stream redirection to guaranteed consistent output (as for unix `2>1`)

Each line stream contain tags which specifies categories, so next chained process can perform actions according to tag

###### Stdout tags (inside `[` `]`) 

```
[Data]  `input line`
[Pass]  `input line`
[Error] `input line`
[Warn]  `input line`
```

## Process filter with tag

> (output warnings and error)
```
gcc[Warn|Error] -c file
```