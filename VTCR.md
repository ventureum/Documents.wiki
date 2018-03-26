# APIs

## getNextProjectHash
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