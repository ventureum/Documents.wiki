# Resources

* http://www.reactnativeexpress.com
* https://reactnavigation.org
* https://github.com/jondot/awesome-react-native
* https://infinite.red/ignite
* https://reactnativeseed.com/
* https://nativebase.io/
* https://medium.com/@learnreact/container-components-c0e67432e005

# Install React Native on Ubuntu 16.04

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

# raise inotify limit
echo 999999 | sudo tee -a /proc/sys/fs/inotify/max_user_watches     && \
  echo 999999 | sudo tee -a /proc/sys/fs/inotify/max_queued_events  && \
  echo 999999 | sudo tee -a /proc/sys/fs/inotify/max_user_instances && \
  watchman shutdown-server
```

2. Install [react-native](https://facebook.github.io/react-native/docs/getting-started.html)

3. If you are running a virtual machine,  set connection to bridge, disable all virtual machine internet adapters in control panel 

# How to set up web3.js with CRNA

This is a simple guide to get you started with using the Ethereum Javascript API ([web3.js](https://github.com/ethereum/web3.js/)) with the Create React Native App project. This is not an in-depth guide.

1. Make sure you have Node version 6 or later installed, if not, get it on the [Node website](http://nodejs.org/)

	`node --version`
    
    
2. Install [Create React Native App](https://github.com/react-community/create-react-native-app)

	`npm install -g create-react-native-app`
    

3. Use create-react-native-app to create the project boilerplate

	`create-react-native-app my-app`

4. Install [node-libs-browser](https://github.com/webpack/node-libs-browser)
	
    `npm install --save node-libs-browser`


5. Create a file called *rn-cli.config.js* on the root of the project and add the following code into it:
	
    ```javascript
   	const extraNodeModules = require('node-libs-browser');
    
   	module.exports = {
   	  extraNodeModules,
   	};
	```

6. Create a file called *global.js* on the root of the project and add the following code into it:

	```javascript
    // Inject node globals into React Native global scope.
	global.Buffer = require('buffer').Buffer;
	global.process = require('process');

        if (typeof btoa === 'undefined') {
          global.btoa = function (str) {
            return new Buffer(str, 'binary').toString('base64');
          };
        }

        if (typeof atob === 'undefined') {
          global.atob = function (b64Encoded) {
           return new Buffer(b64Encoded, 'base64').toString('binary');
          };
        }
	```
    
7. Import the *global.js* file into your *[App.js]()* file
	
    ```javascript
   	import './global';
   	```
    
8. Install [babel-preset-es2015](https://www.npmjs.com/package/babel-preset-es2015)
	
	`npm install --save-dev babel-cli babel-preset-es2015`
    
9. Now we can install the [web3.js api](https://github.com/ethereum/web3.js/) 

	`npm install --save web3`
    

10. Require the API in your App.js file

	```javascript
    const Web3 = require('web3');
   	```

11. Add the following code inside your React component in App.js to get started with consuming the API. The code will print information of the latest block on the console.

	```javascript
    componentWillMount() {
      const web3 = new Web3(
        new Web3.providers.HttpProvider('https://mainnet.infura.io/')
      );

      web3.eth.getBlock('latest').then(console.log)
    }
	```
    
12. Test it

	`npm start`
    
    or
    
	`npm run ios`
    
    or
    
    `npm run android`

For more examples on the API usage, visit the [web3.js documentation](https://github.com/ethereum/wiki/wiki/JavaScript-API).

# Eltwallet

## iOS

First, update your Xcode to the latest version, this may take about 1 hour.

Then, clone the project. After cloning, run:

```
alias rni="kill $(lsof -t -i:8081); rm -rf ios/build/; react-native run-ios"
```

Then, run:

```
npm install react-native-cli -g
yarn install
react-native upgrade
react-native link
rni
```

Notice: `react-native link` will popup a sentry website, just close it and press `CTRL+C` in terminal.

`rni` will print an error about `CFBundle...`, open Xcode and select `ios/eltwallet.xcodeproj` to open the iOS project.

Follow the picture below:

![](https://i.imgur.com/9pBKPre.jpg)

You will find a `RNUserDefaultsIOSTests` in `TARGETS`, right click it and select `delete`.

Next, open `index.js`, scroll to the bottom, change `Eltwallet` to `eltwallet`.

run `rni` again, now everything should work properly.

## Android

1. install Android Studio
2. install JDK
3. config env variables: `ANDROID_HOME`, `JAVA_HOME`
4. run `react-native upgrade`, `react-native link`

Open `android/build.gradle`, change the gradle version number inside `buildscript > dependencies > classpath` to `3.0.1`.

Add below code to the end of `android/build.gradle`:

```
subprojects {
  project.configurations.all {
     resolutionStrategy.eachDependency { details ->
        if (details.requested.group == 'com.android.support'
              && !details.requested.name.contains('multidex') ) {
           details.useVersion "27.1.0"
        }
     }
  }
}
```

Open `android/gradle/gradle-wrapper.properties`, change gradle version to `/gradle-4.1-all.zip`.

Open `android/app/src/build.gradle` and `android/app/bin/build.gradle`, modify android version like below:

```
compileSdkVersion 26
buildToolsVersion "26.0.0"

defaultConfig {
    applicationId "com.eltwallet"
    minSdkVersion 21
    targetSdkVersion 26
    versionCode 1
    versionName "1.0"
    ndk {
        abiFilters "armeabi-v7a", "x86"
    }
}
```

Run `react-native run-android`, if you see `undefined object ...` error, open `android/app/src/main/java/com/eltwallet/MainApplication.java`, link libraries manually:

```
import com.facebook.react.ReactApplication;
import com.facebook.react.ReactNativeHost;
import com.facebook.react.ReactPackage;
import com.facebook.react.shell.MainReactPackage;
import com.facebook.soloader.SoLoader;
import com.bitgo.randombytes.RandomBytesPackage;
import org.reactnative.camera.RNCameraPackage;
import com.horcrux.svg.SvgPackage;
import io.sentry.RNSentryPackage;
import br.com.classapp.RNSensitiveInfo.RNSensitiveInfoPackage;
import com.bitgo.randombytes.RandomBytesPackage;
import com.BV.LinearGradient.LinearGradientPackage;
import com.hieuvp.fingerprint.ReactNativeFingerprintScannerPackage;
import com.aakashns.reactnativedialogs.ReactNativeDialogsPackage;
import com.lugg.ReactNativeConfig.ReactNativeConfigPackage;
import org.reactnative.camera.RNCameraPackage;
import io.sentry.RNSentryPackage;

protected List<ReactPackage> getPackages() {
  return Arrays.<ReactPackage>asList(
    new MainReactPackage(),
    new RandomBytesPackage(),
    new RNCameraPackage(),
    new SvgPackage(),
      new RNSentryPackage(MainApplication.this),
      new RNSensitiveInfoPackage(),
      new LinearGradientPackage(),
      new ReactNativeFingerprintScannerPackage(),
      new ReactNativeDialogsPackage(),
      new ReactNativeConfigPackage()
  );
}
```

Open `android/app/bin/src/main/AndroidManifest.xml`, modify `package="com.eltwallet"`. Also change package names inside `android/app/BUCK`.

# FAQ

1. Android/sdk/build-tools/23.0.1/aapt": error=2, No such file or directory

Run
```
sudo apt-get install libc6:i386 libncurses5:i386 libstdc++6:i386 lib32z1 libbz2-1.0:i386
```

2. Cannot connect to chrome debugger-ui

```
Go to your phone or AVD, select "Dev Settings" from the Developer Menu, then update the "Debug server host for device" setting to match the IP address of your computer.
```

3. Unable to debug app with 'No 'Access-Control-Allow-Origin' header is present' error

```
Install the extension "Allow-Control-Allow-Origin" in your chrome browser
```