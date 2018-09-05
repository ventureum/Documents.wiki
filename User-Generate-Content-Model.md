# Overview

Contents are generated from **boards**, each board is an independent forum (like a subreddit), usually associated with a token (e.g. VTX Community Forum uses VTX). Users (represented by an address) are able to post/reply/upvote in a forum, and also interact with contents (e.g. airdrop, bounty). A special board called board:all aggregates and ranks all posts from all boards, which is similar to subreddit/all.

Contents of a post/reply are either (1) stored on IPFS, and the corresponding IPFS generated hashes are stored on-chain, or (2) stored on our dynamodb database. We provide both choices to our users on our frontend.

Contents are written in Markdown format, and are dynamically rendered on our app.

We follow [Backfeed Protocol](https://backfeed.cc/assets/docs/TechnicalSummary.pdf) for our reputation system and reward mechanism. 

Both rewards and reputation system are governed in a centralised manner (a.k.a backend servers).

## Boards

- Board
  - board:all         (All posts from boards)
  - board:0x...       (Posts from a specific board)
- Comment
  - comment: [postHash] (Comments on a post defined by postHash)
- Audit
  - audit: [boardId]    (Audits on a specific board)
- Airdrop
  - airdrop: [boardId]  (Airdrops on a specific board)

## Normal Post/Reply

A post/reply is specific to a board defined by a boardId. The content of a post follows markdown format. Both post and reply are upvote-able.

## Audit Event

An **Audit Event** is an audit targeting a specific event. Within an audit event, regulators posts audits with evidence, and investors upvotes audits.

Audit post is first committed into the forum contract, then tracked by our backend server.

Author must meet "minimum credit score" to post an audit.

## Airdrop Event

An **Airdrop Event** includes an contract action, with which users get airdrop tokens.

Airdrop post is first committed into the forum contract, then tracked by our backend server.

Author must be pre-authorized in order to post.

## UI Design
![](https://i.imgur.com/1Hmb4qN.png)
![](https://i.imgur.com/yel1l5F.png)
![](https://i.imgur.com/UNAyMTE.png)

## Based on activity model from getstream.io

```js
{
  "actor" : "[string] User Public Address",
  "verb"  : "[string] [submit | reply | upvote]"
  "object": "[string] [post:hash | reply:hash]"，
  "foreign_id": same as object,
  "time": [string] timestamp,
  "rewards": [float] reward value
}
```
### Retrieve Content

Given an IPFS_hash, typically we should return the following object
```
  "content" : {
    "title" : "[string] Title of the content",
    "text"  : "[string] Text of the content"
  },
```

## Reward and Reputation System

Our system is based on Backfeed protocol. Please see (https://www.overleaf.com/read/knbyyssqsnxw) for latest updates.

### Value function

Value function defines the conversion mechanism between VTX tokesn and reputation. The function anchors on the USD value of VTX tokens by specifying a conversion factor \beta , which will be continuously adjusted to reflect the change of VTX token value.

Formally, the value (in repuation system) of x VTX is:

<a href="https://www.codecogs.com/eqnedit.php?latex=Value(x)=&space;\beta&space;x" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Value(x)=&space;\beta&space;x" title="Value(x)= \beta x" /></a>

### Evaluation set

For simplicity, we choose to use a binary evaluation set (up and downvotes).

### Reputation flow

#### Reputation cost for new contributions (Post/Reply/Audit)

We apply a fixed-cost scheme:

- Post:  10 Reputation
- Reply: 1 Reputation
- Audit: 100 Reputation 

#### Reputation issuance for new contributions (Post/Reply/Audit)

<a href="https://www.codecogs.com/eqnedit.php?latex=max\{0,&space;0.01&space;*&space;\|X\|&space;*&space;median\{r_x&space;*&space;d_x&space;|&space;x&space;\in&space;X\}&space;\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?max\{0,&space;0.01&space;*&space;\|X\|&space;*&space;median\{r_x&space;*&space;d_x&space;|&space;x&space;\in&space;X\}&space;\}" title="max\{0, 0.01 * \|X\| * median\{r_x * d_x | x \in X\} \}" /></a>

where X is a set of evaluators for this contribution, and d_x is the binary decision ({-1,1}) of an evaluator x.

Payouts will occur at a fixed interval. If the current payout value is greater than the last payout value, the difference is sent to the contributor.  

#### Reputation flow upon evaluation

- Evaluation cost

We choose s = 0.01, and alpha = 1

<a href="https://www.codecogs.com/eqnedit.php?latex=Cost(s,&space;r_k,&space;V_k)&space;=&space;0.01&space;*&space;r_k&space;*&space;(1-\frac{V_k}{R})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Cost(s,&space;r_k,&space;V_k)&space;=&space;0.01&space;*&space;r_k&space;*&space;(1-\frac{V_k}{R})" title="Cost(s, r_k, V_k) = 0.01 * r_k * (1-\frac{V_k}{R})" /></a>

- Evaluation Updates

First, we deduct the cost

<a href="https://www.codecogs.com/eqnedit.php?latex=r'_{k}&space;=&space;r_k&space;-&space;Cost(s,r_k,&space;V_k)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?r'_{k}&space;=&space;r_k&space;-&space;Cost(s,r_k,&space;V_k)" title="r'_{k} = r_k - Cost(s,r_k, V_k)" /></a>

Then, we update all previous evaluations (i < k) with respect to a contribution






### Retrieve token address associated with a post from Forum contract

```solidity
function getToken(bytes32 postHash) returns (address)
```

### Retrieve reward value associated with a post from Forum contract

```solidity
function rewards(bytes32 postHash) returns (uint)
```

## Workflow (Draft)
```js


async function test() {
  var stream = require('getstream')

  // server side
  client_server = stream.connect('ju3pey94bxm5', '8qrnjxhaga9rs6hen5jch5w3tyv3t7khwuesgruy95mkutq8ptcvp7zq4fz8ft28')

  // client side
  client_client = stream.connect('ju3pey94bxm5', null, '38296')

  // server side
  user1_server = client_server.feed('user', '1')
  //client side, get token from server api
  user1_client = client_client.feed('user', '1', user1_server.token)

  // server side
  user2_server = client_server.feed('user', '2')
  // client side
  user2_client = client_client.feed('user', '2', user2_server.token)

  // server side
  comment_server = client_server.feed('comment', '0x63fb981c4406cf4c43047d484d0dea745d3a17cd')
  // client side
  comment_client = client_client.feed('comment', '0x63fb981c4406cf4c43047d484d0dea745d3a17cd', comment_server.token)

  // clear previous data, for testing only
  await user1_server.removeActivity({foreignId: 'post:0xe0a22d8f528048ea7dc39fd660d2ac1f1c959569'})
  await user1_server.removeActivity({foreignId: 'post:0xe0a22d8f528048ea7dc39fd660d2ac1f1c959560'})
  await user1_server.removeActivity({foreignId: 'reply:0xe0a22d8f528048ea7dc39fd660d2ac1f1c959569'})

  // user 1 follows all boards
  await user1_client.follow('board', 'all', { keepHistory: true })

  // user 2 follows board 0x2640de046bcf7a86bcae86e3276d711948670969 and 0x2640de046bcf7a86bcae86e3276d711948670960
  await user2_client.follow('board', '0x2640de046bcf7a86bcae86e3276d711948670969', { keepHistory: true })
  await user2_client.follow('board', '0x2640de046bcf7a86bcae86e3276d711948670960', { keepHistory: true })

  // user 2 follows all boards
  await user2_client.follow('board', 'all', { keepHistory: true })

  activity = {
    actor: '0x2710490eccd09b395fe4deaf1db6af0821735783',  // msg.sender
    verb: 'submit',
    object: 'post:0xe0a22d8f528048ea7dc39fd660d2ac1f1c959569', // post:[post hash]
    foreign_id: 'post:0xe0a22d8f528048ea7dc39fd660d2ac1f1c959569',
    time: new Date(),
    rewards: 0, // rewards (in ETH) can be withdrawn by poster

    // copied to board 0x2640de046bcf7a86bcae86e3276d711948670969 and a special board:all
    to:["board:all", "board:0x2640de046bcf7a86bcae86e3276d711948670969"]
  }

  activity2 = {
    actor: '0x2710490eccd09b395fe4deaf1db6af0821735783',
    verb: 'submit',
    object: 'post:0xe0a22d8f528048ea7dc39fd660d2ac1f1c959560',
    foreign_id: 'post:0xe0a22d8f528048ea7dc39fd660d2ac1f1c959560',
    time: new Date(),
    rewards: 100,
    to:["board:all", "board:0x2640de046bcf7a86bcae86e3276d711948670960"]
  }

  comment = {
    actor: '0x2710490eccd09b395fe4deaf1db6af0821735783', // msg.sender
    verb: 'reply',
    object: 'reply:0xe0a22d8f528048ea7dc39fd660d2ac1f1c959569', // reply:[reply hash]
    foreign_id: 'reply:0xe0a22d8f528048ea7dc39fd660d2ac1f1c959569',
    post: 'post:0x63fb981c4406cf4c43047d484d0dea745d3a17cd', // post:[post hash]
    time: new Date(),
    to:["comment:0x63fb981c4406cf4c43047d484d0dea745d3a17cd"] // copied to post's comments
  }

  // submit a post
  // in our actual implementation, this is done on the server side
  // we continously monitor events of our forum contract, when a new post/reply is created on chain,
  // we add the corresponding activities to getstream
  rv = await user1_client.addActivity(activity)
  console.log(rv)

  activity.rewards += 100

  // update a post, here we need a server side mapping: activity.object -> activity object
  // e.g. post:0xe0a22d8f528048ea7dc39fd660d2ac1f1c959560 -> activity2
  // since we need both foreign_id and time of an activity to update
  //
  // This step is done on the server side. Once an "Upvote" event is found in the latest block,
  // we user the server side mapping to update an activity's reward value
  rv = await client_server.updateActivities([activity])
  console.log(rv)

  // submit a post
  await user1_client.addActivity(activity2)

  // get user2's feed (from all boards)
  rv = await user2_client.get({limit:5})
  console.log(rv)

  // comments

  // comment on post 0x63fb981c4406cf4c43047d484d0dea745d3a17cd
  await user1_client.addActivity(comment)

  // get comments for post 0x63fb981c4406cf4c43047d484d0dea745d3a17cd
  rv = await comment_client.get({limit:5})
  console.log(rv)
}

test()
```

## Ranking (Preliminary)

We use post's reward value, timestamp, and number of comments to rank posts within a board.

To rank posts in board:all
Tokens's value fluctuate, thus, it is not suitable to simply use rewards of a post to rank posts from board:all. 

## API

### Feed Authentication

* Endpoint: /feed_token

* Request

```js
{
  feedSlug: [string] slug of the feed
  userId: [string]
}
```

* Reponse

```js
{
  token: [string] feed token
}
```

### Get Profile

* Endpoint: /get-profile

* Request

```js
{
  actor: [string] // address of an actor,
}
```

* Response

```js
{
  "ok" [bool],
  "message" [ErrorInfo],
  "profile": {
      "actor": [string],
      "actorType ": [string] [USER, KOL, ADMIN],
      "rewardsInfo": [Number]，
  }
}
```

### Profile

* Endpoint: /profile

* Request

```js
{
  "actor": [string],
  "userType": [string] [USER, KOL, ADMIN]
}
```

* Response

```js
{
  "ok" [bool],
  "message" [string],
}
```

### Session

Admin is able to attach a fixed-length session to a post by setting up starting time, ending time and session info.

* Endpoint: /attach_session

* Request

```js
{
  "actor": [String],
  "postHash": [String],
  "startTime": [Unix Timestamp],
  "endTIme": [Unix Timestamp],
  "content": {
    "title": [String],
    "text": [String],
    "subtitle": [String]
  }
}
```

* Response

```js
{
  "ok" [bool],
  "message" [string]
}
```
 
Get session info of a post

* Endpoint: /get_session

* Request

```js
{
  "postHash" [String]
}
```

* Response

```js
{
  "actor": [String],  // actor who setup the session
  "postHash": [String],
  "startTime": [Unix Timestamp],
  "endTIme": [Unix Timestamp],
  "content": {
    "title": [String],
    "text": [String],
    "subtitle": [String]
  }
}
```


### Feed Post


* Endpoint: /feed_post

* Request

```js
{
  "ok" [bool],
  "message" [string]
}
```

* Response

```js
{
  "actor": [String],
  "boardId": [String],
  "parentHash": [String],
  "postHash": [String],
  "typeHash": [String], (the first 4 bytes of the sha3 hash of the post type ["POST", "COMMENT", "AIRDROP"])
  "content": {
    "title": [String],
    "text": [String],
    "subtitle": [String],
    "image": [String]
  },
  "getStreamApiKey": [String | Optional],
  "getStreamApiSecret": [String | Optional]
}
```

* Response

```js
{
  "ok" [bool],
  "message" [string]
}
```

* Request Example

```js
{
  "actor": "0xa9B0cF09F88B95cE9596524bD15147f8664B85bF",
  "boardId": "0xc6c260628ca29dfacadb60c8bb41d15dadc0dbc133680f7322b1a1008739b64f",
  "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "postHash": "0x7c941ac4025eec64b104ca0518fc690da23e2443352b45fcd2c292318aaf634c",
  "typeHash": "2fca5a5e",
  "content": {
    "title": "titleSample111",
    "text": "Introduction",
    "image": "https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg?auto=compress&cs=tinysrgb&h=750&w=1260",
    "subtitle": "Introduction As part of I'm he's “best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow ..."
  },
  "getStreamApiKey": "c7hwtx39gue5",
  "getStreamApiSecret": "3xv25ttctta7eut7avex7zskm5y4k999h9ynpfhk7wq32wqxz5ywc9b239n4mhzk"
}
```

### Get Feed Post

* Endpoint: /get_feed_post

* Request 

```js
{
  postHash: [string]
}

```

* Response 

```js
{
  "post": {
      "actor": [String],
      "boardId": [String],
      "parentHash": [String],
      "postHash": [String],
      "type": [String], (post type ["POST", "COMMENT", "AIRDROP"])
      "content": {
           "title": [String],
           "text": [String],
           "subtitle": [String],
           "image": [String]
      }
      "rewards": [Number],
      "repliesLength": [Number]
  },
  "ok" [bool],
  "message" [string]
}
```
* Request Example 

```js
{
  "postHash": "0x007"
}
```

* Response Example 

(1) postHash does not exist 

```js
{
  "post": {
    "content": {}
  },
  "ok": false,
  "message": "No Post exists for postHash: 0x007"
}
```

(2) postHash exists 

```js
{
  "post": {
    "actor": "0xa9B0cF09F88B95cE9596524bD15147f8664B85bF",
    "boardId": "0xc6c260628ca29dfacadb60c8bb41d15dadc0dbc133680f7322b1a1008739b64f",
    "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "postHash": "0x7c941ac4025eec64b104ca0518fc690da23e2443352b45fcd2c292318aaf634c",
    "type": "POST",
    "content": {
      "title": "titleSample111",
      "text": "Introduction",
      "subtitle": "Introduction As part of I'm he's “best practices” series. we wanted to describe our best practices for setting up! feeds for a simple photo sharing application. These feeds allow ...",
      "image": "https://images.pexels.com/photos/991438/pexels-photo-991438.jpeg?auto=compress&cs=tinysrgb&h=750&w=1260"
    }
  },
  "ok": true
}
```

### Feed Upvote

* Endpoint: /feed_upvote

* Request 

```js
{
  "actor": [String],
  "boardId": [String],
  "postHash": [String],
  "value": [Number]  (1 or -1)
}
```

* Response

```js
{
  "ok" [bool],
  "message" [string]
}
```

* Request Example 

```js
{
  "actor": "0xdavid007",
  "boardId": "0xc6c260628ca29dfacadb60c8bb41d15dadc0dbc133680f7322b1a1008739b64f",
  "postHash": "0x7c941ac4025eec64b104ca0518fc690da23e2443352b45fcd2c292318aaf634c",
  "value": 1
}
```

* Response Example without enough reputations

```js
{
  "ok": false,
  "message": "Not enough reputations to consume for voting"
}
```

* Response Example without error

```js
{
  "ok": true
}
```

### Refuel Reputations

* Endpoint: /refuel_reputations

* Request 

```js
{
  "userAddress": [String],
  "reputations": [Number],
}
```

* Response

```js
{
  "ok" [bool],
  "message" [string]
}
```

* Request Example

```js
{
  "userAddress": "0x007",
  "reputations": 1000
}
```
* Request Example

```js
{
  "ok": true
}
```

### Get Reputations

* Endpoint: /get-reputations

* Request 

```js
{
  "userAddress": [String]
}
```

* Response

```js
{
  "ok" [bool],
  "message" [string],
  "reputations": [Number]
}
```
* Request Example 

```js
{
  "UserAddress": "0xa9B0cF09F88B95cE9596524bD15147f8664B85bF"
}
```


* Response Example 

```js
{
  "ok": true,
  "reputations": 9997
}
```