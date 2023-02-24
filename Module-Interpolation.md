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

ADD1-. +.-> OUT
    MAIN--> OUT
    OUT--> APP
    APP --compress --> COMPRESS

ADD2-. +.-> OUT
```

Repacking is like ordering things like you want, or cleaning your room