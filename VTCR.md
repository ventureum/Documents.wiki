# APIs

## Regulators Contract

### Regulators

**Constructor of Regulator contract**

* Input

```
address tokenAddr : VTH Token address
bool _DEBUG:  DEBUG option
```

### DEBUG_approve
**Approve an address to be regulator, only when DEBUG is set to true**
* Input

```
address addr : address to be approved
```

### DEBUG_disapprove
**Disapprove an address to be regulator, only when DEBUG is set to true**
* Input

```
address addr : address to be disapproved
```

### isRegulator

**Returns true if the provided address is a regulator, otherwise returns false**

* Input

```
address addr : address of a member in Ventureum ecosystem
```

* Output

```
bool : indicating whether the address owner is a regulator
```



## Registry Contract
### getNextProjectHash
**Returns the next project's hash given current project's hash**


Note that our list is in non-increasing chronological order,
i.e. latest added item is at the front of the list.

* Input

```
bytes32 curr : Current project's hash, curr = 0x0 if curr is the head of the list
```

* Output

```
bytes32 next : Next project's hash 
```

* Examples

```js
module.exports = async function(callback) {
    var accounts = await web3.eth.getAccountsPromise();
    console.log(accounts);
    var registry = await Registry.deployed();
    await registry.apply("test0", 500000, {from: accounts[0]});
    await registry.apply("test1", 500000, {from: accounts[0]});
    await registry.apply("test2", 500000, {from: accounts[0]});
    await registry.apply("test3", 500000, {from: accounts[0]});

    var tmp = await web3.sha3("test0");
    console.log(tmp);
    tmp = await web3.sha3("test1");
    console.log(tmp);
    tmp = await web3.sha3("test2");
    console.log(tmp);
    tmp = await web3.sha3("test3");
    console.log(tmp);

    var next = 0;
    var num;
    do {
        next = await registry.getNextProjectHash.call(next);
        num = new Eth.BN(next.substring(2), 16);
        console.log(num);
    } while(!num.eq(new Eth.BN('0')));
}

```

### listings
**Returns the listing info of a project**

* Input
```
bytes32 projectHash : Project's hash
```

* Output
A flattened listing struct
```js
struct Listing {
        uint applicationExpiry; // Expiration date of apply stage
        bool whitelisted;       // Indicates registry status
        address owner;          // Owner of Listing
        uint unstakedDeposit;   // Number of unlocked tokens with potential risk if challenged
        uint challengeID;       // Identifier of canonical challenge
        string projectName;     // Project Name
}
```

* Examples
```js
module.exports = async function(callback) {
    var accounts = await web3.eth.getAccountsPromise();
    console.log(accounts);
    var registry = await Registry.deployed();

    await registry.apply("test0", 500000, {from: accounts[0]});
    var rv = await registry.listings.call(web3.sha3("test0"));
    console.log(rv);
}
```
