# Team collaboration:
### Slack:
* Workspace: ventureum-team.slack.com 
* Please use Slack for all work related topic and conversations.
* Daily team standup: You will receive a notification from geekbot every morning at 10:00 am. There, you can give a breif work report of yeasterday and what you are going to do today. 
### Wechat:
* Any non work related topic goes to Wechat group. 


# Work Machine Setup
## OS Setup:
* Recommand:Ubuntu 16.04.4 LTS (VM or dual boot)
* Usable: MacOS

## Docker Setup:
* [Register a Docker account](https://hub.docker.com)
* [Download Docker CE](https://www.docker.com/community-edition)

After installation:
* Create a bash script file, copy paste the following:
```bash
#!/bin/bash
sudo xhost +
sudo docker run -ti --net=host -e DISPLAY -v /tmp/.X11-unix -v ~/projects:/root/projects ventureum/dev:latest
```

> If you get the error `sudo: xhost: command not found` with macOS, install [XQuartz](https://www.xquartz.org/) and re-login your macOS account.

Note that we are using -v to map ~/projects (local) to /root/projects (container), adjust the path if needed.

[Click here for additional information.](https://github.com/ventureum/Documents/wiki/Docker)

## Editor Setup:
Install the following plug-in:
* [Ethereum Solidity or equivalent](https://packagecontrol.io/packages/Ethereum)
* [Solium](http://solium.readthedocs.io/en/latest/user-guide.html#index-9)
* [Js Standard](https://github.com/standard/standard)
* [ES6 and JSX Syntax or equivalent](https://github.com/babel/babel-sublime)

## Readings: 
* [TCR (IMPORTANT!)](https://medium.com/@ilovebagels/token-curated-registries-1-0-61a232f8dac7)
* [Understanding of Transaction vs Call (IMPORTANT!)](http://truffleframework.com/docs/getting_started/contracts)
* [CarbonVote](https://github.com/EthFans/carbonvote)
* [ES6 Features](https://github.com/lukehoban/es6features)

## Local Setup (Optional):
You can rely on Docker container without installing any of these on your machine.
* Node Js 8
* Git

Through node package manager (npm):
```bash
* npm install truffle@4.1.7 --g
* npm install ganache-cli --g
```

## Test run:
Have a test run to make sure you have everything setup properly.

[Click here for instructions.](https://github.com/ventureum/Documents/wiki/VUI)
