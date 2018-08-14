## Feed System Backend Overview

Feed System Backend is responsible for subscribing logs to fetch feed activity info from forum events, storing activity info in dynamoDB and pushing feed activities into GetStream

## Precondition

Make sure you have checked out the lastest master for TCR-lite and Niagara

## Work Flow

### Get the latest version of docker with `Go` set up

```
docker pull ventureum/dev
```

### Start geth

1. log into a new docker environment (DOCKER_ONE)

```
docker ps  (get container id)
sudo docker exec -it <container_id> bash 
```

2. Start geth (Keep it running)

```
geth --dev --dev.period 2 --rpc --rpccorsdomain="*"  --ws --wsport 8546 --wsorigins "*" --networkid 1337 --targetgaslimit 5000000 --rpcaddr="0.0.0.0" --rpcapi "eth,net,web3,debug"
```

Note: if you would like to use geth console to send tx,  use `geth attach ws://127.0.0.1:8546`


### Deploy Forum 

1. log into a new docker environment (DOCKER_TWO)

```
docker ps  (get container id)
sudo docker exec -it <container_id> bash 
```

2. Build and Deploy Forum 

```
cd /root/projects/TCR-lite
rm -rf build/
truffle compile
truffle migrate --reset
```

3. From the deployment log, get the forum adress

e.g.

```
Running migration: 2_deploy_contracts.js
  Deploying SafeMath...
  ... 0x2bd79b638a64873ac4cff17913fb46c27c44844a8ed11e07e73bf54b9fcc4744
  SafeMath: 0xcce202d21a4cde26723793933c635c567da6be91
  Deploying VetXToken...
  ... 0xc7f1fb8d2c6d4f04926e752f854a05afbc20df4e4e08a6489ea330abbde9c331
  VetXToken: 0xa2542491ec02782aa7710e235a7db9ec5cd70303
  Deploying DLLBytes32...
  ... 0xc4da54f2cc5d1b5596aa9e1073d0b3c499b33df4caf19c254c8ef2ed2144417e
  DLLBytes32: 0xc2e5114ba00c4e8b672dcbc3b95d30e70327d85c
  Linking DLLBytes32 to Registry
  Linking DLLBytes32 to Forum
  Deploying Registry...
  ... 0xd92f9d1bfada4396d72dfb9fd846801c2029d223b09efebf8a0248ae9592941a
  Registry: 0x12a4c49ada5a570ce1b2577898585abd68d6bb7e
  Deploying Forum...
  ... 0x040db30b05574063fc206261ed3f1d6ec7855db90277a3b17fe55aa0b82a3411
  Forum: 0x3f860eb3a8163fcc9ad293df8bbee92842d56638
Saving successful migration to network...
  ... 0xb6ba66cdc716bf8b3586d84949de03cb497bba608d8a38ab7f720082cdbfec52
Saving artifacts...
```

-  `Forum: 0xc10b6dd2052de7c059969634623b71c52258297a` shows the address is `0xc10b6dd2052de7c059969634623b71c52258297a`


## Start Feed Log Subscription Job

1. Log into a new docker environment (DOCKER_THREE)

```
docker ps  (get container id)
sudo docker exec -it <container_id> bash 
```

2. Edit environment variables

```
sudo vi  ~/.profile
```
- Add your environment variables values (aws, GetStream and forum address) in .profile i.e
- `FORUM_ADDRESS` value comes from the forum address above for the deployed forum

```
export PATH=$PATH:/usr/local/go/bin:$GOPATH/bin
export GOPATH=/root/projects/Niagara/aws/go/
export FORUM_ADDRESS=0xc10b6dd2052de7c059969634623b71c52258297a 
export AWS_ACCESS_KEY_ID=1223
export AWS_SECRET_KEY=123
export AWS_REGION=ca-central-1
export STREAM_API_KEY=132135
export STREAM_API_SECRET=882130
export DB_USER=root
export DB_PASSWORD=root1234
export DB_NAME=feedsysproduct
export DB_HOST=feedsystemproduct.cmtkgtusnicp.ca-central-1.rds.amazonaws.com
```

- After adding, run 

```
source ~/.profile
```

3. Check Go status

```
go version
```
- you should see the result  `go version go1.10.3 linux/amd64`

4. Set up PostgresDB

```
cd /root/projects/Niagara/aws/go/src/jobs/v2/feed_events_table_creator
go run feed_events_table_creator.go
```

5. Start Job 

```
cd /root/projects/Niagara/aws/go/src/jobs/v2/feed_event_log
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

## Test Log Subscription

1. switch to DOCKER TWO, and under `/root/projects/TCR-lite`, create a test JS script e.g. test.js

```js
const Forum = artifacts.require('Forum')
const VetXToken = artifacts.require('VetXToken')

const boards = [
  '0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000001',
  '0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000002',
  '0x0000000000000000000000000000000000000000000000000000000000000040']

const posts = [
  '0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000004',
  '0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000005',
  '0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000022']

const ipfsPaths = [
  '0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000001000004',
  '0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000002000099',
  '0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000003000111']

module.exports = async function () {
  async function run () {
    let forum = await Forum.deployed()
    let token = await VetXToken.deployed()
    await forum.addBoard(boards[0], token.address)
    await forum.post(boards[0], web3.toHex(0), posts[0], ipfsPaths[0])
  }
  await run()
}

```

- This example will send a post event

2. Run test script test.js 

```
truffle exec test.js
```

3. Switch to DOCKER_THREE and you will see the logged results

e.g.

```
2018/07/12 08:16:33 Get Forum Address: 0xb832fcbfe7bec66114a60aad1fd29ce23f09bdd2
2018/07/12 08:16:33 Connecting to Ethereum EthClient
2018/07/12 08:16:33 Connected to Ethereum EthClient
2018/07/12 08:16:33 Connecting to GetStream Client
2018/07/12 08:16:33 Connected to GetStream Client
2018/07/12 08:16:33 Connecting to Dynamodb Client
2018/07/12 08:16:33 Connected to Dynamodb Client
2018/07/12 08:16:33 Subscribing to logs at Forum Address: 0xb832fcbfe7bec66114a60aad1fd29ce23f09bdd2
2018/07/12 08:16:33 Subscribed to FilterLogs
2018/07/12 08:16:59 Processing Event: {Poster:0xf7D2a4746B06566B92DFF1bc0a67adBa9aD738a7 BoardId:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000003 ParentHash:0x0000000000000000000000000000000000000000000000000000000000000000 PostHash:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000056 IpfsPath:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000002000089 Timestamp:+1531383419}
2018/07/12 08:16:59 Added feed activity to GetStream with object: reply:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000056 by user 0xf7D2a4746B06566B92DFF1bc0a67adBa9aD738a7
2018/07/12 08:17:00 Successfully added ItemForFeedActivity to Feed Events Table with object: reply:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000056
2018/07/12 08:17:03 Processing Event: {Poster:0xf7D2a4746B06566B92DFF1bc0a67adBa9aD738a7 BoardId:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000003 ParentHash:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000056 PostHash:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000023 IpfsPath:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000003000122 Timestamp:+1531383423}
2018/07/12 08:17:03 Added feed activity to GetStream with object: reply:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000023 by user 0xf7D2a4746B06566B92DFF1bc0a67adBa9aD738a7
2018/07/12 08:17:03 Successfully added ItemForFeedActivity to Feed Events Table with object: reply:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000023
2018/07/12 08:17:07 Processing Event: {Poster:0x0000000000000000000000000000000000000007 BoardId:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000003 PostHash:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000056 Value:+2000 Timestamp:+1531383427}
2018/07/12 08:17:07 Successfully added rewards 2000 to ItemForFeedActivity with object: post:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000056
2018/07/12 08:17:07 Rewards updated to 8000 for ItemForFeedActivity with object: post:0x0d1d4e623d10f9fba5db95830f7d3839406c6af2000000000000000000000056
```
