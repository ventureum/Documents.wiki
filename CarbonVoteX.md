### Design
[[https://github.com/ventureum/Documents/blob/master/CarbonVoteX.png|alt=octocat]]

### Contract
```js
contract CarbonVoteX {
  struct Poll {
    // voter address => choice => votes
    // choice can be hashed value of voting options
    // e.g. sha3("choice #1"), sha3("choice #2")
    mapping (address => mapping(bytes32 => uint)) public votes;
    uint startTime;
    uint endTime;
    bytes32 uuid;
  }
  
  // associative container of staking events
  // uuid => PollInfo
  mapping (bytes32 => Poll) public polls;

  // ERC20 token
  ERC20 public token;
  
  // @param tokenAddr address of an ERC20 token
  // @param master address which is able to write votes
  // the master address is owned by a backend server
  constructor (address tokenAddr, address master) public;

  // @param uuid UUID (hash value) of a poll
  // @param startTime starting time (unix timestamp) of the event
  // @param endTime ending time (unix timestamp) of the event
  // register a new poll
  // Note that we do not allow re-registrations for the same UUID
  function register(bytes32 uuid, uint startTime, uint endTime) public;
  
  // @param uuid UUID (hash value) of a poll 
  // An address decides to vote in a poll, notify system
  // to track its balance
  // emit Track() event to notify the backend server
  function trackBalance(bytes32 uuid) public;
  
  // @param voter address of a voter
  // @param uuid UUID (hash value) of a poll
  // @param votes number of votes to register
  // called by the backend server, write the number of votes
  // a voter
  //
  // this function is only accessible by master address
  function registerVotes(address voter, bytes32 uuid, uint votes) public;

  // @param uuid UUID (hash value) of a poll
  // @param voteMeta vote meta data
  // @param votes number of votes to redeem for voteMeta
  // After the poll finishes, and have already called registerVotes()
  // vote for "choice"
  // deduct the total number of votes available by votes
  function vote(bytes32 uuid, bytes32 choice, uint votes) public;
  
  // @param voter address of a voter
  // @param uuid UUID (hash value) of a poll
  // @param choice the choice of the poll
  // returns the number of votes for choice "choice" by "voter" in poll "uuid"
  // typically called by other contracts
  function getVotes(address voter, bytes32 uuid, bytes32 choice) returns (uint) public;
}
```
