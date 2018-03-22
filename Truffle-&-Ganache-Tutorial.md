## Truffle
Truffle is pre-installed on ventureum/dev docker image

* Compile contracts

```
truffle compile
```

* Deploy contracts

```
truffle migrate --reset
```
Make sure you have a network running before doing 'migrate'.

> If you use docker on macOS, set `host` to `docker.for.mac.localhost` inside `truffle.js`. `localhost` or `127.0.0.1` won't work.

Optionally, add --network tag to specify a network

see [Truffle Configuration](http://truffleframework.com/docs/advanced/configuration)
* Execute external scripts

```
truffle exec test.js
```

Example test.js

```js
var fs = require("fs");

var Registry = artifacts.require("Registry");

web3.eth.getAccountsPromise = function () {
    return new Promise(function (resolve, reject) {
        web3.eth.getAccounts(function (e, accounts) {
            if (e != null) {
                reject(e);
            } else {
                resolve(accounts);
            }
        });
    });
};

module.exports = async function(callback) {
    var accounts = await web3.eth.getAccountsPromise();
    console.log(accounts);
    var registry = await Registry.deployed();
    await registry.apply("test1", 50000, {from: accounts[1]});
}
```

* Build files

```
./build/contracts
```
which contains abi and address of compiled/deployed contracts, which follows [Truffle Contract Schema](https://github.com/trufflesuite/truffle-contract-schema). Also check out [Truffle Contract JS](https://github.com/trufflesuite/truffle-contract) for usages.

## Ganache
A pretty testrpc for quick testing
http://truffleframework.com/ganache/
