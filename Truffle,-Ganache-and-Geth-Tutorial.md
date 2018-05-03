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

## Geth

1. Installation 
https://github.com/ethereum/go-ethereum/wiki/Installation-Instructions-for-Ubuntu

2. Boot up dev chain with rpc connection, and 2 seconds block time
```
geth --dev --dev.period 2 --rpc --rpccorsdomain="*" --networkid 1337 --targetgaslimit 5000000 --rpcaddr="0.0.0.0" --rpcapi "eth,net,web3,debug"
```

> Add `--rpcaddr` option on macOS, like: `geth --dev --dev.period 2 --rpc --rpcaddr="0.0.0.0" --rpccorsdomain="*" --networkid 1337 --targetgaslimit 5000000 --rpcapi "eth,net,web3,debug"`

3. Open a new terminal, attach geth console with the dev chain
```
geth attach http://localhost:8545
```

4. Check balance of the dev account and transfer ethers
```
web3.fromWei(eth.getBalance(eth.accounts[0]), "ether")

eth.sendTransaction({from: eth.accounts[0], to: '0x90F8bf6A479f320ead074411a4B0e7944Ea8c9C1', value: web3.toWei(10000, "ether")})
```

Here we have sent 1 ether to 0x90F8bf6A479f320ead074411a4B0e7944Ea8c9C1 which can be then used for testing

#### Common problems with Geth
* Invalid Sender when sending a TX from metamask

Make sure your geth chainId is the same as the networkId,  use --networkid to set a network id.