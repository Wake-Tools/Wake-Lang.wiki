## Repacking

Abstract --> Concrete 

```mermaid
flowchart LR
    MAIN(package)
    ADD1(package)
    ADD2(package)
    APP[(module.tar)]
    COMPRESS[(publish.gzip)]

ADD1-.-> APP
    MAIN-.-> APP
    APP --compress --> COMPRESS
ADD2-.-> APP
```

Repacking is like ordering things like you want, or cleaning your room

## Extract


```mermaid
flowchart LR
    FILE1([virtual file])
    FILE2([virtual file])
    FILE3([virtual file])
    APP[(module.tar)]
    COMPRESS[(publish.gzip)]

COMPRESS-- extract -->APP
subgraph Virtual Environement
APP -.-> FILE1
APP -.-> FILE2
APP -.-> FILE3
end
```
## Virtual environment

Tar file my act as encapsulated environment 

This as many advantage:
* Doesn't pollute the whole OS
* Single file is easier to manipulate
* Better performance on copy/move
* Version interpolation
* Safer, wake manage in/out
* Run executable without extraction (on supported OS)

## Snapshot


