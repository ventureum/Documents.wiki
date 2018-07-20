## IDE 
We use GOLAND for coding. 

Download and install [GOLAND](https://www.jetbrains.com/go/) 

Note: You can use your school email to get a free lisence

## Install Docker plugin in GOLAND

1. Open GOLAND (menu) -> Preferences.
2. Press Plugins.
3. Type `Docker Integration` in search field.
4. Choose `Docker Integration`
5. Press Install.
6. When plugin is installed, press Restart GOLAND.

## Enable Docker Support plugin in GOLAND
[See `To enable Docker support` Part ](https://www.jetbrains.com/help/idea/docker.html)

## Get the latest version of docker with `Go` set up

```
docker pull ventureum/dev
```

## Run a container from an existing image

[See `To run a container from an existing image` Part ](https://www.jetbrains.com/help/idea/docker.html#run-containers)

[[https://s3.ca-central-1.amazonaws.com/docs.ventureum.io/docker_image.png]]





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