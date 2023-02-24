## Repacking

Abstract --> Concrete 

```mermaid
flowchart LR
    MAIN[[Package]]
    ADD1[Package]
    ADD2([addon])
    OUT[[Merge]]
    APP[(Package)]

ADD1-. +.-> OUT
    MAIN--> OUT
    OUT-- build --> APP


ADD2-. +.-> OUT
```