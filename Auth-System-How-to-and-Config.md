# Auth System How-to and Config
- [How to obtain an Access Token](#How-to-obtain-an-Access-Token)
- [How to get data from an Access Token](#How-to-get-data-from-an-Access-Token)
- [How to send an HTTP request with Access Token](#How-to-send-an-HTTP-request-with-Access-Token)
- [Things need to be verified by methods once requests passed the Authorizer](#Things-need-to-be-verified-by-methods-once-requests-passed-the-Authorizer)
- [API Gateway Configuration ](#API-Gateway-Configuration)

##  <a name="How-to-obtain-an-Access-Token">How to obtain an Access Token</a>
#### First, generate an Access Token
* Generate a 24-character long URI as your Request Key, in Js you can use:
```js
const nanoid = require('nanoid/non-secure')
let requestKey = 'key'
requestKey = nanoid(24)
const url = 'https://telegram.me/Milestone_Auth_bot?start=' + requestKey
```
* Use `https://telegram.me/Milestone_Auth_bot?start=${requestKey}` to initiate a chat with the Telegram Authentication bot (@Milestone_Auth_bot).
* Press start. Shortly later you should see a message noticing you go back to Milestone. Your Access Token is ready to be fetched.
* Alternatively, or in the future, you can type `/start ${requestKey}` to @Milestone_Auth_bot to generate a new token. Just make sure you keep the requestKey until you've gotten your Access Token.
#### Fetch your token
* Send a HTTP GET request to `https://8r20kpyoif.execute-api.us-west-1.amazonaws.com/alpha/get-access-token?key=${requestKey}`
* You should get something like this:
```
{
  "statusCode":200,
  "ok":true,
  "accessToken": `${AccessToken}` // String
}
```
#### Note: 
- The Access Token is only available for 60 seconds. After that, the Token will be deleted, and you would have to generate a new one.
- The Access Token is valid for 24 hours.

##  <a name="How-to-get-data-from-an-Access-Token"> How to get data from an Access Token</a>
* There are a lot of libraries that can decode a JWT for different language. You can choose one from  https://jwt.io/
* The public key we are using:
`MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAhNWB6luNPIwci4XMZWyoXagwytZbM+uObkRc3wf3EI9IkBUFsLzfd1vMDut7goG2ll43uqM0L+d7U34rOalK8YK0yRxwLqTj5ksAfZJW7CqjUNUuOKFCKyC/D9vhUo6HSKwnAXPYRDY4fbp6UwteuwTJiQgE8FE+0EjD5lrkJHMK4veciKbiahyCsiWsgjPu0vqBaqv7SMZMtlftwVF/5qPOUckAALJ2mhtHahkx+EEoBtwRv2i20HbB6nye55I1VYcOBBY7Ztc1yO1dAvLAEEjr0GWY7QsizEJh3eoQ5lu0wUQQJzkX0quuqTpN9QCqCRV3piD/97gEUkVvWSUI0wIDAQAB` 
#### Node Js
* `npm install jsonwebtoken`
```js
const jwt = require('jsonwebtoken')
const JWTRS256_PUBLIC = `-----BEGIN PUBLIC KEY-----\n${PUBLIC_KEY}\n-----END PUBLIC KEY-----`
const verifiedToken = jwt.verify(token, JWTRS256_PUBLIC, { algorithms: ['RS256'] })
const { actor, username, telegramId } = verifiedToken.data
```
* `jwt.verify(token, JWTRS256_PUBLIC, { algorithms: ['RS256'] })` returns a object with the following structure:
```
{ 
  exp: Unix timestamp of expiration date (second) [number],
  data: { 
    actor: user's UUID [sting],
    telegramId: TelegramId [number],
    username: username [string]
  },
  iat: Unix timestamp of issued date (second) [number] 
}
```
#### Other languege
It should be a similar process.
#### **Important Note**
* Please specify the algorithms in the decode/verify options (like above), there is a security vulnerability in the code if it is not specified.
* Read more: https://auth0.com/blog/critical-vulnerabilities-in-json-web-token-libraries/

##  <a name="How-to-send-an-HTTP-request-with-Access-Token">How to send an HTTP request with Access Token</a>
* Use Axios: https://github.com/axios/axios
* `npm install --save axios`
* You can create an `axios` instance, and put the headers setting in the `config`. Use the instance for all the subsequent calls. That way you won't have to specify the headers everytime you send an HTTP request that needs the Access Token.
* For example, getting the details of a post from alpha:
```js
const feedSysAPI = axios.create({
  baseURL: 'https://7g1vjuevub.execute-api.ca-central-1.amazonaws.com/alpha',
  headers: {
    'Authorization': 'YOUR_ACCESS_TOKEN', // not decoded
    'Content-Type': 'application/json'
  }
})
feedSysAPI.post(
  `/get-feed-post`,
  {
    'postHash': postHash, 
    'requestor': requester, // actor's UUID
    'getStreamApiKey': STREAM_API_KEY, // optional
    'getStreamApiSecret': STREAM_API_SECRET // optional
  })
```
##  <a name="Things-need-to-be-verified-by-methods-once-requests-passed-the-Authorizer">Things need to be verified by methods once requests passed the Authorizer</a>
As mentioned in the Authentication System design document, after the request passed the primary check performed by the authorizer lambda function, a secondary check must be performed to prevent JS injection attack.
* When the lambda function received the event from API gateway, the request body of the original HTTP POST request will be placed in '_event.body_', '_event.principalId_' tells you who is really making API call.
*** 
Secondary Check
* if _event.principalId_ == 'superUser', then proceed with method execution.
* else if _event.principalID_ == event.body.actor, then proceed with method execution.
* else reject with errorMessage of "Read access forbidden"
***
* The existence of 'superUser' is to allow back-end bots and developers to make changes/queries on behalf of intended users.
#### The following methods needs to perform the secondary check after userAuthorizer:

(Last updated on November 21, 2018)
- Feed Authentication
- Profile
- Get Actor UUID From Public Key
- Get Actor Private Key
- Add Tracked Wallet Addresses
- Delete Tracked Wallet Addresses
- Get Tracked Wallet Addresses
- Feed Post
- Get Feed Post
- Get Recent Posts
- Feed Upvote
- Get Recent Votes
- Subscribe Board
- Unsubscribe Board
- Set Next Redeem
- Get Next Redeem
- Get Redeem History
- Get Proxy Voting Info
- Get Batch Proxy Voting Info

#### The following methods do **not** need to perform the secondary check, but cannot be called by users. (No changes are needed to methods)
(Last updated on November 21, 2018)
- Dev Refuel
- Set Token Pool
- Set Actor Private Key
- Deactivate Actor
- Project
- Delete Project
- Milestone
- Add Milestone
- Activate Milestone
- Finalize Milestone
- Delete Milestone
- Objective
- Delete Objective
- Rating Vote
- Get Rating Vote List
- Get Batch Rating Vote List
- Update Available Delegate Votes
- Update Received Delegate Votes
- Update Batch Available Delegate Votes
- Update Batch Received Delegate Votes
- Add Proxy Voting For Principal
- Add Proxy
- Delete Proxy
- Finalize Validators

#### The following methods do **not** need to perform the secondary check and can be called by users. (No changes are needed to methods)
(Last updated on November 21, 2018)
- Get Redeem Block Info
- Get Proxy List
- Get Project
- Get Project List
- Get Project Id By Admin
- Get Milestone
- Get Objective
- Get Rating Vote List
- Get Batch Rating Vote List
- Get Finalized Validators
- Get Batch Finalized Validators

##  <a name="API-Gateway-Configuration">API Gateway Configuration </a>
There are three changes need to be done for the Authentication System to work on existing APIs.
* Navigate to API Gateway console, and click on the API that you want to use the Authentication System. In this example, we click on **"_Feed System Aws Gateway_"**, and then **_"Resources"_**
* Choose the target method; click **"Method Request"** and make the circled changes.
![Method Request](https://i.imgur.com/JJO4zFc.png)

* Go to **"Integration Request"**, and make the following changes.
![Integration Request](https://i.imgur.com/0v9CRGT.png)
For your convenience:
```js
{ 
    "principalId": "$context.authorizer.principalId",
    "body": $input.json('$')
}
```

