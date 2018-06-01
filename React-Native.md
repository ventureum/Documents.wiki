In ventureum/dev docker

1. Install watchman

```
# checkout, compile & install
git clone https://github.com/facebook/watchman.git
cd watchman/
git checkout v4.9.0
sudo apt-get install -y autoconf automake build-essential python-dev libssl-dev libtool pkg-config
./autogen.sh
./configure
make
sudo make install
```

2. Install [react-native](https://facebook.github.io/react-native/docs/getting-started.html)

3. If you are running a virtual machine,  set connection to bridge, disable all virtual machine internet adapters in control panel 

