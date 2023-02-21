### Consider this process chain

```mermaid
flowchart LR
    WAKE[(wake)] 
    GDB[gdb]
    APP[app]

    WAKE-- #gdb app --> GDB
    GDB-- run --> APP
```