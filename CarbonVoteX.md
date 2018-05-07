### Design
[[https://github.com/ventureum/Documents/blob/master/CarbonVoteX.png|alt=octocat]]

#### Workflow
0. Voter starts the process by calling a frontend function **getVotes()**

1. To cover the TX cost of calling registerVotes() from our backend server, a voter must send sufficient ethers to the CarbonVoteX contract by calling sendGas() function. 

For example, the estimateGas of registerVotes() is 50000 units, the the voter must send 50000 * gasPrice wei to the CarbonVoteX contract by sending out a TX:

```js
CarbonVoteX.sendGas({from: voterAddress, value: 50000 * gasPrice})
```

This procedure is initiated automatically by **getVotes() (frontend)**

2. The frontend getVotes() dispatch an action by calling an API /carbonvotex/getVotes

The body of the request is a json object:

```js
{
   pollId: hash value of a pollId
   voter: address of the voter
}
``` 

3. The backend server receives the request, and starts the validation process, which checks

(a) Whether the voter has sent sufficient ethers, by calling the following contract function:
```js
CarbonVoteX.getGasSent(bytes32 pollId, address voter) public returns (uint)
```
which returns the number of wei received

(b) Whether the endBlock of the Poll has passed, by calling

```js
CarbonVoteX.polls.call(pollId)
```
to get the poll data.

4. After all the request has been validated, the backend server send a TX by calling 

```js
let votes = await Token.balanceOf(address voter, {blockNumber: endBlock})
CarbonVoteX.writeVotes(bytes32 pollId, address voter, uint votes)
```

5. The final step is the vote action, executed by a voter, by calling

```js
CarbonVoteX.vote(bytes32 uuid, bytes32 choice, uint votes)
```

### Backend API

1. AWS API Gateway
2. AWS Lambda
3. nodejs
4. Interact with chains using Infura apis

### Contract Interface
```js
contract CarbonVoteX {
  struct Poll {
    // voter address => choice => votes
    // choice can be hashed value of voting options
    // e.g. sha3("choice #1"), sha3("choice #2")
    mapping (address => mapping(bytes32 => uint)) public votes;
    // map voter's address to the voter's available votes
    mapping (address => uint) public availableVotes;
    //map voter's address to the amount of gas sent
    mapping (address => uint) pubic gasSent;
    uint startTime;
    uint endTime;
    bytes32 pollId;

    // ERC20 token
    ERC20 token;
  }
  
  // associative container of staking events
  // pollId => PollInfo
  mapping (bytes32 => Poll) public polls;

  
  // @param master address which is able to write votes
  // the master address is owned by a backend server
  constructor (address _master) public;

  // @param pollId pollId (hash value) of a poll
  // @param endBlock ending time (block number) of the event
  // @param tokenAddr the address of an ERC20 Token
  // register a new poll
  // Note that we do not allow re-registrations for the same pollId
  function register(bytes32 _pollId, uint _startTime, uint _endTime, address _tokenAddr) public;
  
  // @param pollId pollId (hash value) of a poll
  // @param voter address of a voter	
  // @param votes number of votes to write
  // can only be called by the master address
  function writeAvailableVotes(bytes32 _pollId, address _voter, uint _votes) public;
  
  // @param pollId pollId (hash value) of a poll
  // @param voter address of a voter
  // returns the number of available votes
  function readAvailableVotes(bytes32 pollId, address voter) public returns (uint);

  // @param pollId pollId (hash value) of a poll
  // @param voteMeta vote meta data
  // @param votes number of votes to redeem for voteMeta
  // After the poll finishes, and have already called registerVotes()
  // vote for "choice"
  // deduct the total number of votes available by votes
  function vote(bytes32 pollId, bytes32 choice, uint votes) public;
  
  // @param pollId pollId (hash value) of a poll
  // @param voter address of a voter
  // @param choice the choice of the poll
  // returns the number of votes for choice "choice" by "voter" in poll "pollId"
  // typically called by other contracts
  function getVotingResult(bytes32 pollId, address voter, bytes32 choice) returns (uint) public;
}
```
