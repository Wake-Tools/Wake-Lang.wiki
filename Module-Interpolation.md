## Repacking

Abstract --> Concrete 

```mermaid
flowchart LR
    MAIN[[package]]
    ADD1[package]
    ADD2([addon])
    OUT[[merge]]
    APP[(module.tar)]
    COMPRESS[(publish.gzip)]

ADD1-.-> OUT
    MAIN--> OUT
    OUT--> APP
    APP --compress --> COMPRESS

ADD2-.-> OUT
```

Repacking is like ordering things like you want, or cleaning your room

## Extract


```mermaid
flowchart LR
    FILE1([file1])
    FILE2([file2])
    FILE3([file3])
    FILE4([file4])
    APP[(module.tar)]
    COMPRESS[(publish.gzip)]

COMPRESS-- extract -->APP

APP -.-> FILE1
APP -.-> FILE2
APP -.-> FILE3
APP -.-> FILE4
```
