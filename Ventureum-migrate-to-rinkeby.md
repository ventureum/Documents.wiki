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
