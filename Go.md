## IDE 
We use GOLAND for coding. 

Download and install [GOLAND](https://www.jetbrains.com/go/) 

Note: You can use your school email to get a free lisence

## Install Docker plugin in GOLAND

[Docker plugin](https://www.jetbrains.com/help/idea/docker.html)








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