```
sudo docker run -d --restart unless-stopped --name listener --net=host -v ~/ventureum:/ventureum ventureum/listener:latest
sudo docker run -d --restart unless-stopped --name loom --net=host -v ~/loom:/loom ventureum/loom:latest


```