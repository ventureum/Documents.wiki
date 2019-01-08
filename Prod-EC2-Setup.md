Loom and Listener are packaged as container services.

Docker files can be found at: https://github.com/ventureum/ventureum/tree/master/v2_proto/docker

```
sudo docker run -d --restart unless-stopped --name listener --net=host -v ~/ventureum:/ventureum ventureum/listener:latest
sudo docker run -d --restart unless-stopped --name loom --net=host -v ~/loom:/loom ventureum/loom:latest

```

## Limit log size

Modify /etc/docker/daemon.json
```
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "1g",
    "max-file": "5"
  }
}
```