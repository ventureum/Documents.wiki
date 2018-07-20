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

## Create container from an existing image

[See `To run a container from an existing image` Part ](https://www.jetbrains.com/help/idea/docker.html#run-containers)

Using the setting below to set up container:


- Command line options 

```
--security-opt="apparmor=unconfined" --cap-add=SYS_PTRACE
```

- Bind mounts ( use your own host path)

[[https://s3.ca-central-1.amazonaws.com/docs.ventureum.io/bind_mount.png]]

- Port bindings

[[https://s3.ca-central-1.amazonaws.com/docs.ventureum.io/port_binding.png]]


Result: 

[[https://s3.ca-central-1.amazonaws.com/docs.ventureum.io/docker_image.png]]


## Debug (use Feed System Backend example)

1. Check Environment Setting in Container 

```
cat  ~/.profile

```

   Make sure you have the following setting 

```
export PATH=$PATH:/usr/local/go/bin:$GOPATH/bin
export GOPATH=/root/projects/Niagara/aws/go/
```

2. Set up [Feed System Backend](https://github.com/ventureum/Documents/wiki/Feed-System-Backend-Set-Up-and-Test)
   
   The only difference is the step 5 in [Start Feed Log Subscription Job](https://github.com/ventureum/Documents/wiki/Feed-System-Backend-Set-Up-and-Test#start-feed-log-subscription-job), do: 

```
go get -u github.com/derekparker/delve/cmd/dlv
go build -gcflags='-N -l'
dlv --listen=:40000 --headless=true --api-version=2 
```

3. Set Remote Debug in GOLAND

  go to GOLAND menu "Run | Edit Configurations…" and add a new `Go Remote` configuration, fill in the remote host 
  IP (localhost) and port number (40000) 

[[https://s3.ca-central-1.amazonaws.com/docs.ventureum.io/remote_debug.png]]

4. Mark Breaking Points (click the side bar to label breaking points (Red Points))

[[https://s3.ca-central-1.amazonaws.com/docs.ventureum.io/breaking_points.png]]

More details about (breaking points)[https://www.jetbrains.com/help/idea/using-breakpoints.html]

5. Run Remote Debug

Go to GOLAND menu "Run | Run …" and choose the configuration you have set in Step 3.  Then You will see:
 
[[https://s3.ca-central-1.amazonaws.com/docs.ventureum.io/debug_window.png]]

Container will show log: 

[[https://s3.ca-central-1.amazonaws.com/docs.ventureum.io/backend_log.png]]