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
cat file -| console
         -| error_manager
```

###### Each level of sub-pipe take an extra `-`

```
cat file -| console
         -| filter --| action
                   --| error_manager
         -| GUI
```

## Pipe redirection 

There no pipe redirection as the unix style.

Synchronicity is a key element for Wake, and with 2 separate stream, output is divergent

> Consider: for every command, stderr is redirected to stdout (as for unix `2>1`). 

Wake use Tag instead of complex redirected stream, as a result of more intuitive expressions

## Tag

