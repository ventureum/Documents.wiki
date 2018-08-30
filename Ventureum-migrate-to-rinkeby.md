# Test-net

We choose rinkeby as the test-net.

mnemonic:

```loop include whale off rule whip betray report grief cancel gadget park```

# Env setting:

In the file `solidity/.env`, the `provider` should always be `on`, the `durationConfig` depends on alpha or demo,
If in alpha test mode, the `durationConfig` should be `normal`;
If in demo test mode, the `durationConfig` should be `test`;

e.g.:
For deploy to `alpha.ventureum.io`:

```
{
    "provider": "on",
    "durationConfig": "normal"
}
```

For deploy to `demo.ventureum.io`:

```
{
    "provider": "on",
    "durationConfig": "test"
}
```

#  deploy ventureum

clone the latest version of ventureum repo,  go to `solidity` folder, and set the `Env setting` as above, then migrate all contract to rinkeby

```
git clone https://github.com/ventureum/ventureum.git
truffle migrate --reset --network rinkeby 
```

It will take a bit of time to deploy to rinkby(about 45 - 60 min）


### tips:
If you want migrate contracts as a background process, you can use following code to migrate:

```
truffle migrate --reset --network rinkeby > output&
```

When migrate finished, you can check migrate information on `output` or `build/contracts`


# Constants 

For all duration config constants, store in `config/durationConfig`. 

For any changes of duration config, you can modify the initial `DurationConfig` or `test version`:

```
  let DurationConfig = {
    refundDuration: duration.days(30),
    minMilestoneLength: duration.days(60),
    ratingStageMaxStartTimeFromEnd: duration.days(30),
    ratingStageMinStartTimeFromBegin: duration.days(7),
    refundStageMinStartTimeFromEnd: duration.days(7),
    applyStageLength: duration.days(7),
    commitStageLength: duration.days(1),
    revealStageLength: duration.days(1)
  }
``` 

- `refundDuration`: The ETHER locked time after investor refund project token. e.g.: An investor refund 30 ethers in refund stage, after 30 days, he can withdraw those 30 ethers.

- `minMilestoneLength`: The minimum milestone length require. e.g.: An milestone length at least 60 days.

- `ratingStageMaxStartTimeFromEnd`: The rating stage max start time from milestone end. e.g.: Start rating stage must before milestone end time - 30 days.

- `ratingStageMinStartTimeFromBegin`: The rating stage min start time from milestone begin: e.g.: Start rating stage must after milestone begin time + 7 days.

- `refundStageMinStartTimeFromEnd`: The refund stage minimum start time from milestone end. e.g.: Start refund stage must after milestone end time - 7 days.

- `applyStageLength`: Apply stage length, which means after project register, if no one challenge the project in apply stage length, then this project will be whitelisted.

- `commitStageLength`: The length of the commit stage.

- `revealStageLength`: The length of the reveal stage.

# Demo function (backdoor script)

Demo function (backdoor script) store in `script/demo`

To use it create project in any stage, you can simply `exec` script with project name:

(e.g.: create a project `demoProject1` which is whitelisted)
```
truffle exec script/demo/whitelistProject.js demoProject1
```