# Installation

```
sudo npm install
cp ./react-scripts/config/* ./node_modules/react-scripts/config/
npm start
```

Generate contract JSON files(read [VTCR](https://github.com/ventureum/Documents/wiki/VTCR)) and copy into `public/contracts/`.

Build

```
npm run build
```

**Notice: since addresses are changed, each time you run `truffle migrate`, remember to copy all JSON files again and clear browser cache.**

# Components in progress

## Application

#### Apply a new project(tested)

URL: [http://localhost:3000/apply](http://localhost:3000/apply)

Steps:

1. input project name
2. click `Submit` button
3. confirm the metamask transaction

Notice:

1. vth param of `registry.apply()` is hard-coded to `500000` in JS

#### Request Voting Rights(tested)

URL: [http://localhost:3000/account](http://localhost:3000/account)

Steps:

1. input vote rights amount
2. click `Request Voting Rights` button
3. confirm the metamask transaction

#### Withdraw Voting Rights(tested)

URL: [http://localhost:3000/account](http://localhost:3000/account)

Steps:

1. click `Withdraw VTH` button
2. confirm the metamask transaction

#### Project List(tested)

URL: [http://localhost:3000/projects](http://localhost:3000/projects)

Steps:

1. click `Next` and `Prev` buttons

Notice:

1. pagination control params are setted in `state`

#### Project Challenge(tested)

URL: [http://localhost:3000/projects](http://localhost:3000/projects)

Steps:

1. submit a project application at [http://localhost:3000/apply](http://localhost:3000/apply)
2. goto [http://localhost:3000/projects](http://localhost:3000/projects)
3. click `challenge` button
4. confirm the metamask transaction

#### Project Challenge Commit(tested)

URL: [http://localhost:3000/projects](http://localhost:3000/projects)

Steps:

1. challenge a project
2. click `commit` button
3. input token amount, choose option and click `Download Commit` button
4. click `VOTE TO` button
5. confirm the metamask transaction