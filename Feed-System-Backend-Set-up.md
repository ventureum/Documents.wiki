## Feed System Backend Overview

Feed System Backend is responsible for subscribing logs to fetch feed activity info from forum events, storing activity info in dynamoDB and pushing feed activities into GetStream

## PreConditions 

### Get the latest version of docker with `Go` set up

```
docker pull ventureum/dev
```

### Start geth

1. log into a new docker environment

```
docker ps  (get container id)
sudo docker exec -it <container_id> bash 
```

2. Start geth (Keep it running)

```
geth --dev --dev.period 2 --rpc --rpccorsdomain="*"  --ws --wsport 8546 --wsorigins "*" --networkid 1337 --targetgaslimit 5000000 --rpcaddr="0.0.0.0" --rpcapi "eth,net,web3,debug"
```

### Deploy Forum 

1. log into a new docker environment 

```
docker ps  (get container id)
sudo docker exec -it <container_id> bash 
```

2 Build and Deploy Formum 

````
cd /root/projects/TCR-lite

```



## Workflow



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



6 Deploy Formum 




6. Start Job 

```
cd /root/projects/Niagara/aws/go/src/jobs/feed_event_log
go run feed_event_log.go
```

You will see something like below

```
2018/07/12 03:04:40 Get Forum Address: 0xb3d5558995d829b6f6876f5c0046368dcaa379b6
2018/07/12 03:04:40 Connecting to Ethereum EthClient
2018/07/12 03:04:40 Connected to Ethereum EthClient
2018/07/12 03:04:40 Subscribing to logs at Forum Address: 0xb3d5558995d829b6f6876f5c0046368dcaa379b6
2018/07/12 03:04:40 Subscribed to FilterLogs

```
