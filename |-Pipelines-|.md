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

###### Example filter file content, before sending output to app:

```
cat file | grep filter | app
```

## T pipe `-|`

> Duplicate stdout to 2 branch pipe

###### Example 

```
app file -| console
         -| error_manager
```

###### Each level of sub-pipe take an extra `-`

```
app file -| console
         -| filter --| action
                   --| error_manager
         -| GUI
```

