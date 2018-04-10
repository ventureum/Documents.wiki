# JS/React

We use [standard](https://standardjs.com)

flycheck javascript-eslint has been preinstalled for spacemacs in the dev docker container, just use it.

# Solidity

We use [Solium](https://www.getsolium.com)

The .soliumrc.json can be found at /root in dev container

```js
{
  "extends": "solium:recommended",
  "plugins": [
    "security"
  ],
  "rules": {
    "quotes": [
      "error",
      "double"
    ],
    "indentation": [
      "error",
      4
    ]
  }

```

Flycheck with solium-checker has been pre-configured for spacemacs.