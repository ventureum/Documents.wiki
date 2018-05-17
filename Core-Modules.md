# Deployer

Deployer contract deploys core modules for a project in the registry.

```solidity
  contract Deployer {
     // Create a storage contract for a project
     function createStorage(bytes32 projectHash) public;
     function getStorage(bytes32 projectHash) public;
  }
```

1. Deployment Data

  Deployment data is stored as key-value pair in a hash table, using the Storage Contract:

  ```solidity
  contract Storage {
     // Storage Types
     mapping(bytes32 => uint) private uIntStorage;
     mapping(bytes32 => address) private addressStorage;
     mapping(bytes32 => string) private stringStorage;
     mapping(bytes32 => bool) private boolStorage;

     // More storage types to add
     
     // Setter and Getter functions for each storage type
     function setUint(bytes32 _key, uint _value) external onlyOwner {
        uIntStorage[_key] = _value;
     } 

     function getUint(bytes32 _key) external view returns (uint) {
        return uIntStorage[_key];
    }
    ...
  }
  ```

  VUI first fetches application data from our database (currently S3), then extract relevant deployment information and write all these data to the chain.

  2. Deploy Core Contracts
     
     In this step, all core contracts are deployed using the deployment data specified in step 1
