Launch a script environment

First element in execution line is always a new separate instance

`@` symbol will limit this instance to be a single instance in for whole system

###### Example (run build.wake with is own session variable): 
```
gdb app1
|
gdb app2
```
> 2 instance of gdb will run simultaneously (run app1 + app2)

###### Example (run @build.wake with is own **unique* session variable): 
```
@gdb app1
|
@gdb app2
```
> only one instance gdb will run (app1)
> the second instance will be notified through stdin
