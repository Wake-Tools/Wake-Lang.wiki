## Repacking

Abstract --> Concrete 

```mermaid
flowchart LR
    MAIN[[Package]]
    ADD1[Package]
    ADD2([addon])
    OUT[[Merge]]
    APP[(Repack.tar)]

ADD1-. +.-> OUT
    MAIN--> OUT
    OUT--> APP


ADD2-. +.-> OUT
```

Repacking is like ordering things like you want, or cleaning your room