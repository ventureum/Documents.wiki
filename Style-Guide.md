# JS/React

We use [standard](https://standardjs.com)

flycheck javascript-standard has been preinstalled for spacemacs in the dev docker container, just use it.

* How to check if flycheck javascript-standard is installed in Spacemacs?

```js
SPC e v
```
to verify installation.

Make sure the output is the same as the following for javascript-standard
```js
Syntax checkers for buffer registry.js in js2-mode:

  javascript-eslint (disabled)
    - may enable:  Automatically disabled!
    - executable:  Found at /usr/bin/eslint
    - config file: missing or incorrect

  javascript-jshint (disabled)
    - may enable:         Automatically disabled!
    - executable:         Not found
    - configuration file: Not found

  javascript-standard
    - may enable: yes
    - executable: Found at /root/projects/VUI_tim/node_modules/.bin/standard

Flycheck Mode is enabled. Use M-m u C-c ! x to enable disabled checkers.
```

If executable is not found, set the javascript-standard executable to [Repo]/node_modules/.bin/standard. Make sure node_modules/.bin/standard exists, otherwise run 
```
npm install
```

More information see [Flycheck](https://github.com/syl20bnr/spacemacs/tree/master/layers/%2Bcheckers/syntax-checking) and [Standard](https://github.com/standard/standard)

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