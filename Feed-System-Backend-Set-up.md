## Feed System Backend Overview

Feed System Backend is responsible for subscribing logs to fetch feed activity info from forum events, storing activity info in dynamoDB and pushing feed activities into GetStream

## Workflow

1. Get the latest version of docker with `Go` set up

```
docker pull ventureum/dev
```

2. log in docker 

```
docker ps  (get container id)
sudo docker exec -it <container_id> bash 
```

3. Edit environment variables

```
cd /root
sudo vi  ~/.profile
```
- Add your environment variables values (aws, GetStream and forum address) in .profile i.e

```
export AWS_ACCESS_KEY_ID=1223
export AWS_SECRET_KEY=123
export AWS_REGION=ca-central-1
export STREAM_API_KEY=132135
export STREAM_API_SECRET=882130
```

- After adding, run 

```
source ~/.profile
```

4. Check Go status

```
go version
```
- you should see the result  `go version go1.10.3 linux/amd64`