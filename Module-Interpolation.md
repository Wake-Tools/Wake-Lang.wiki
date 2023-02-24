## Repacking

Abstract --> Concrete 

```mermaid
flowchart LR
    MAIN[Package]
    ADD1([feature])
    ADD2([addon])
    OUT[[Merge]]
    APP[(Package)]

ADD1-. link.-> OUT
    MAIN-- build --> OUT
    OUT-- build --> APP


ADD2-. link.-> OUT
```