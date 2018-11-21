## How to obtain an Access Token

bot name here...
To be done...

## How to set up an Authorizer
There is already one Authorizer Lambda set up in **Feed System Aws Gateway**.
If you would like to set up a new one:

To be done...

## Things need to be verified by methods once requests passed Authorizer
To be done...

## API Gateway Configuration 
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

