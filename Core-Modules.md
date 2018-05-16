# Deployer

Deployer contract deploys core modules for a project in the registry.

* Deployment Data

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
