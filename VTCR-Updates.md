# VTCR Updates
### General changes:
* Registry is now a Ventureum Module that is owned by its creator. 
* Registry must be connected to the Kernel, and set both ACLHandler and ContractHandler before it can interact with other modules in Ventureum.
* Registry must be given the access rights to call registerProject, setState, SetTokenAddress, and unregisterProject functions in ProjectController.
* Deployment order matters. Please see [../../../test/shared.js](https://github.com/ventureum/ventureum/blob/master/solidity/test/shared.js) and [../../../test/modules/VTCR/registry.js](https://github.com/ventureum/ventureum/blob/master/solidity/test/modules/VTCR/registry.js) for details on deployment order and access right granting.
#### Changes to functions 
##### Contructor
The conctructor now takes 5 parameters instead of 3.

Old:
```
constructor(
        address _tokenAddr,
        address _plcrAddr,
        address _paramsAddr
    )
```
New:
```
constructor(
        address _kernelAddr,
        address _tokenAddr,
        address _plcrAddr,
        address _paramsAddr,
        address _projectControllerAddr
    )
```
Note: 
* @_kernelAddr is the address of Ventureum kernel.
* @_projectControllerAddr is the address of ProjectController.
##### apply(string _project, uint _amount)
* When someone applys for a new project. The registry would do what it did previously and, in addition, [register](https://github.com/ventureum/ventureum/blob/master/solidity/contracts/modules/VTCR/Registry.sol#L135) the new project in ProjectControler along with the project state set to AppSubmitted.
##### whitelistApplication(string _project)
* It now also update the state of _project in ProjectController to be AppAccepted.
##### resetListing(string _project)
* It now also remove _project from ProjectController.
##### withdraw ()
* Withdraw tokens from registry.
* it can only be called by owner (creator of the contract)
#### Changes to file location
* AttributeStore, DLL, and DLLBytes32 are now moved to [../../library](https://github.com/ventureum/ventureum/tree/master/solidity/contracts/library)
* Migration.sol is moved to [../../Migration.sol](https://github.com/ventureum/ventureum/blob/master/solidity/contracts/Migrations.sol)