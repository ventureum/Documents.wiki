# Starting up Frontend
1. Clone https://github.com/ventureum/Chainsfr
2. Setup .env file for local testing
   - (a) Set REACT_APP_CHAINSFER_API_ENDPOINT to your API endpoint (default is test.api.chainsfr.com)
   - (b) (Optional) E2E_TEST_URL to the URL of your webserver, can either be a localhost (http) or [your name].serveo.ventureum.io (https)
   - (c) (Optional) E2E_TEST_GOOGLE_LOGIN_USERNAME, E2E_TEST_GOOGLE_LOGIN_PASSWORD Your google testing account email and password
   - (d) (Optional) E2E_TEST_ANTICAPTCHA_API_KEY=[Your ANTICAPTCHA API key]
   - (e) (Optional) E2E_TEST_METAMASK_PRIVATE_KEY=[ETH private key used for the MetaMask installed during e2e tests]
3. Install npm dependencies - npm i
4. Starting up webserver:
   ```
    "start": "regular start with hot-load and google login activated",

    "start:no-hot-load": "start server without hot-loader, necessary for running e2e tests to prevent navigation timeout",

    "start:no-hot-load:mock-user": "start server with mock user, without hot-loader, necessary for running e2e tests to prevent navigation timeout",
   ```
 

# Cloudformation Stack Deployment

## Deployment Parameters
```
#!/bin/bash
make all ENV=tim ETH_PRIVATE_KEY=[Your ETH private key] BTC_WIF=[Your BTC WIF]
```
* ETH_PRIVATE_KEY and BTC_WIF are used as master keys for the stack, responsible
for sending out transactions, provide public address for frontend.

## Set SES config set destination manually

This part is for notifying senders about invalid recipient email addresses.

SES config set destination cannot be set in template, we must link it to the corresponding SNS topic manually:
1. Create a new destination with name "dest[Env]"
2. Select "Reject", "Bounce", "Complaint" event types
3. Select SNS topic: "EmailErrorTopic[Env]"
4. Save


# Maintenance Mode

## Turn on maintenance mode (frontend)
1. Go to CloudFront Distributions
2. Select desired distribution
3. Click Behaviors tab
4. Edit the behavior corresponding to the origin "S3-maintenance.chainsfr.com"
5. Rewrite Path Pattern from "/disabled/*" to "*"
6. click "Yes, edit" button to activate
7. (optional) may need to invalidate CDN
8. Wait till CDN is refreshed and a maintenance should show up for the distribution

## Turn on maintenance mode (backend)
1. Go to CloudFront Distributions
2. Select desired distribution (e.g. ChainsfrApiTest)
3. Click Behaviors tab
4. Edit the behavior corresponding to the origin "ChainsfrApiMaintenanceBucket"
5. Rewrite Path Pattern from "/disabled/*" to "*"
6. click "Yes, edit" button to activate
8. Wait till CDN is refreshed and API should return either 405 or 503

## Turn off maintenance mode
1. Follow all steps in "Turn on maintenance mode" section
2. Rewrite Path Pattern from "*" to "/disabled/*"

# E2E Tests Config

## .env values
```
# auto start web server for e2e tests
E2E_TEST_START_SERVER=true

E2E_TEST_URL: http://localhost:3000
E2E_TEST_GOOGLE_LOGIN_USERNAME: chainsfre2etest@gmail.com
E2E_TEST_GOOGLE_LOGIN_PASSWORD: test001@chainsfr
E2E_TEST_ANTICAPTCHA_API_KEY: 31bcd81e717381c65e14c22e1e9bca5f
E2E_TEST_METAMASK_PRIVATE_KEY: 8C5ADC1C5B2B2C5CE19E3E283B6F6D8EAE8F28783E952CE37DB6EB9ECA53F265
```

## Start the test

```
npm run tests:e2e
```

This auto starts a web server and run the e2e tests

# Github Action Local Testing

This is useful when you need to modifiy github action files

1. Install [act](https://github.com/nektos/act)
2.  Remove

   ```
    - name: Cache node modules
      uses: actions/cache@v1
      with:
        path: ~/.npm
        key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
        restore-keys: |
          ${{ runner.os }}-node-
   ```
2. Run
```
sudo act pull_request -P ubuntu-latest=nektos/act-environments-ubuntu:18.04 -s E2E_TEST_METAMASK_PRIVATE_KEY=...
-s E2E_TEST_TEST_MAIL_API_KEY=... -s REACT_APP_INFURA_API_KEY=...
```

Example:
```
sudo act pull_request -P ubuntu-latest=nektos/act-environments-ubuntu:18.04 -s E2E_TEST_METAMASK_PRIVATE_KEY=8C5ADC1C5B2B2C5CE19E3E283B6F6D8EAE8F28783E952CE37DB6EB9ECA53F265 -s REACT_APP_INFURA_API_KEY=046d597601b14bb3ac0c73fa71f5ff23 -s E2E_TEST_TEST_MAIL_API_KEY=2f6cc746-e576-42fa-a07e-0a1ba51e0abc

```

to test for pull_request, see act manual for other event types

# Prod Maintenance

1. Keep sufficient balance on the master address

```
0xD3cEd3b16C8977ED0E345D162D982B899e978588
```

Receiving and cancellation requires txs to be sent from the master address
Avoid using the address for mainnet testings

# Infura API keys

* local tests: 9775236247814824bc231e65b1d4972a  (login: timothy@ventureum.io)
* CI: 046d597601b14bb3ac0c73fa71f5ff23 (login: wanghujie@gmail.com)
* [test|staging|prod].chainsfr.com : d7baf33503b9429080cf9b47c8781bab (login: timothywangdev@gmail.com)
* backend: 100db43af19d4ad7b24fe4957bdf5adb (wanghujieus@gmail.com)
   
