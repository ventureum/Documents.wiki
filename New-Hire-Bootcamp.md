Environment setup:
##OS Setup:
* Recommand:Ubuntu 16.04.4 LTS (VM or dual boot)
* Usable: MacOS

##Docker Setup
Register a Docker account: https://hub.docker.com/
Download Docker CE: https://www.docker.com/community-edition
After installation:
Create a bash scrip file, copy paste the following:
```bash
#!/bin/bash
sudo xhost +
sudo docker run -ti --net=host -e DISPLAY -v /tmp/.X11-unix -v ~/projects:/root/projects ventureum/dev:latest
```

> If you get the error `sudo: xhost: command not found` with macOS, install [XQuartz](https://www.xquartz.org/) and re-login your macOS account.

Note that we are using -v to map ~/projects (local) to /root/projects (container), adjust the path if needed.

##Editor Setup
Install the following plug-in:
* Sublime:
* * Ethereum Syntax:
* * * https://packagecontrol.io/packages/Ethereum
* * * Or equivalent for other editors.
* * Solium: 
* * * http://solium.readthedocs.io/en/latest/user-guide.html#installation
* * * http://solium.readthedocs.io/en/latest/user-guide.html#index-9
* * JS Standard:
* * * https://github.com/standard/standard
* * ES6 and JSX Systax:
* * * https://github.com/babel/babel-sublime
* * * Or equivalent for other editors.

##Readings
* TCR(MUST):
* * https://medium.com/@ilovebagels/token-curated-registries-1-0-61a232f8dac7
* CarbonVote:
* * https://github.com/EthFans/carbonvote
* ES6 Features:
* * * https://github.com/lukehoban/es6features

##Local Setup (Optional)
You can rely on Docker container without installing any of these on your machine.
* Node Js 8
* Git
Through node package manager (npm):
```bash
* npm install truffle@4.1.7 --g
* npm install ganache-cli
```