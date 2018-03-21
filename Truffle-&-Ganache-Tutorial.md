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
Optionally, add --network tag to specify a network
see [Truffle Configuration](http://truffleframework.com/docs/advanced/configuration)
* Execute external scripts

```
truffle exec test.js
```

* Build files

```
./build/contracts
```
which contains abi and address of compiled/deployed contracts, which follows [Truffle Contract Schema](https://github.com/trufflesuite/truffle-contract-schema). Also check out [Truffle Contract JS](https://github.com/trufflesuite/truffle-contract) for usages.

