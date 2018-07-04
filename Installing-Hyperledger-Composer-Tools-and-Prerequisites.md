# reference
 * Installing the development environment
    * [stable release](https://hyperledger.github.io/composer/)
    * [next release](https://hyperledger.github.io/composer/next/)

# Core Hyperledger Composer Modules

## Most recent version of Hyperledger Composer tested
 * 0.19.9

## validating what version of composer npm modules are currently installed
```bash
    npm -g ls --depth=0 | grep composer
```

*sample output*
```bash
    ├── composer-cli@0.16.2
    ├── composer-playground@0.16.2
    ├── composer-rest-server@0.16.2
    ├── generator-hyperledger-composer@0.16.2
```

## uninstalling core modules and dependencies
```bash
    npm uninstall -g yo
    npm uninstall -g composer-cli
    npm uninstall -g composer-rest-server
    npm uninstall -g generator-hyperledger-composer
    npm uninstall -g composer-playground
```

## installing core modules and dependencies
    npm install -g yo
    npm install -g composer-cli@0.19.9
    npm install -g composer-rest-server@0.19.9
    npm install -g generator-hyperledger-composer@0.19.9
    npm install -g composer-playground@0.19.9

# nvm

## check that nvm is installed and working
```bash
    nvm —-version
```

## check which versions of node.js are installed
```bash
    nvm ls
```

## use specific version of node.js (use major.minor version from nvm ls)
```bash
    nvm use <version #>
```

## uninstall specific version number (use major.minor version from nvm ls)
```bash
    nvm uninstall <version #>
```

## install current stable release (LTS)
```bash
    nvm install --lts
```

## confirm which version of node.js is currently active
```bash
    node --version
```

## reference 
 * [Installing pre-requisites](https://ibm-blockchain.github.io/develop/installing/installing-prereqs)
 * [Using nvm](https://davidwalsh.name/nvm)