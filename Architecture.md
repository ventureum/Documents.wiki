# The architecture

Ventureum smart contract architecture is based on the idea of an organization being the aggregate of multiple components (called modules) and a pillar that is the Kernel, which governs how these modules can talk to each other and how other entities can interact with them.

The core of all organizations, the Kernel. The Kernel acts as the coordinator of all the components in the ventureum protocol.

It has been kept as small as possible, providing only two main features, upgradeability and authorization.

## Upgradeability

Smart contract upgradeability is a topic we spend a lot of time thinking about at Ventureum. We need to ensure that the ventureum protocol will be securely available for years to come. To achieve that, it is essential to provide a way for upgrading every component in the protocol, including the Kernel itself.

This is made possible thanks to what we call **Module**. This involves separating the smart contract into a data contract which contains the data (variables, structures, mappings etc) with appropriate getters and setters, and a logic contract which contains all of the business logic of how to update this data. The logic contract updates the data through the setters and the data contract only allows the logic contract to call the setters. This allows the logic to be replaced while keeping the data in the same place, allowing for a fully upgradeable system.

The contract can be updated by pointing users to use the new logic contract (through **Kernel** which acts as a resolver) and updating the data contract permissions to allow the new logic contract to be able to execute the setters.

All modules use **Contract Identifier** (CI) to get the address of other modules' logic contracts via Kernel. The Kernel always keeps a list of latest logic contract addresses. When a logic contract is being updated, kernel also simultaneously updates the corresponding contract address. 


## Authorization

Taking advantage of the fact that an address can represent anything, our **Access Control List** (ACL) can simply be based on keeping track of whether a particular address has permission to perform a set of actions on another address. This enables us to push complex authorization logic outside of the Kernel.

When a function of a module is called, the module always communicate with the kernel first to check if such call is authorized. 

# Kernel

Before diving into the implementation details, we would like to introduce the following concepts:

* Contract Identifier (CI)

  - keccak256([Contract Name])
  - setter: 
  ```solidity
  function registerContract(bytes32 CI, address addr)
  ```
  - getter:
  ```solidity
  function contracts(bytes32 namespace) external returns (address);
  ```

* Namespace Contract Identifier (NCI)

  - keccak256([Namespace], [Contract Name])

  - Namespace can be anyting, such as a hash value of a project name
  
  - setter:
  ```solidity
  function registerNCI(bytes32 fromCI, bytes32 NCI, bytes32 CI)
  ```

  - getter:
  ```solidity
  function getCI(bytes32 NCI) external returns (bytes32);
  ```
   

Kernel maintains a mapping between CIs and contract addresses, and provides the following interface to get contract address from a CI

```solidity
function contracts(bytes32 namespace) external returns (address);
```

Kernel also has a mapping between NCIs and CIs, called **NCIMap**. The motivation is that an interface can have multiple implementations, we would like to have a method to specify the exact implementation that will be used for the interface. To solve this problem, we introduce the concept of **namespace**. Within a namespace, all implementations must be specified using the **NCIMap** mapping in kernel. Namespaces with the exact same interfaces can have different implementations.

An example of using NCI in a Module:

```
contract TokenSaleGateWay {
   // buy tokens
   function purchase(bytes32 namespace) external payable {
       ITokenSale(kernel.getCI(keccak256(namespace, "ITokenSale"))).buyTokens(namespace, msg.value);
   } 
}
```

In the purchase function,  we can use NCI to specify the implementing contract with "ITokenSale" interface. 
For instance,  contract FixedPriceTokenSale implements a fixed price token sale,  contract DutchAuctionTokenSale implements a reverse dutch auction token sale. Then, to use contract FixedPriceTokenSale within a namespace, we call 

```solidity
registerNCI(keccak256("TokenSaleGateWay"), keccak256(namespace, "ITokenSale"), keccak256("FixedPriceTokenSale"));
```

 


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
