## MultiHash

IPFS uses [MultiHash](https://github.com/multiformats/multihash) to describe file paths

Currently, they are using sha-256, 32 bytes for their multihash, from which we can get the actual hash using
```js
export function getBytes32FromMultiash(multihash) {
  const decoded = bs58.decode(multihash);

  return {
    digest: `0x${decoded.slice(2).toString('hex')}`,
    hashFunction: decoded[0],
    size: decoded[1],
  };
}
```
where the ```digest``` part is the hash.

See this [file](https://github.com/saurfang/ipfs-multihash-on-solidity/blob/master/src/multihash.js) for details.

### Store IPFS Multihash in Solidity

Since the hash function and the size stay unchanged, we only need to store the ```digest``` part in a bytes32.