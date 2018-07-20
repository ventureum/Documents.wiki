## IDE 
We use GOLAND for coding. 

Download [GOLAND](Dhttps://www.jetbrains.com/go/)










# Debug

* Add

```
 --security-opt="apparmor=unconfined" --cap-add=SYS_PTRACE
```

when starting docker


* Run
```
dlv debug
```

Set a breakpoint and then use the command "continue" to start debugging