# Preparation
Update the `version` info in `package.json`.

# Publish
## Get the Personal Access Token
Get the token with authority on `repo` & `write:packages` from [here](https://github.com/settings/tokens)

## Login GitHub with npm command
```sh
npm login --registry=https://npm.pkg.github.com/ --scope=ran350
> Username: ran350
> Password: (Enter Parsonal Access Token)
> Email: *@gmail.com
```

## How to Comfirm
```sh
npm whoami --registry=https://npm.pkg.github.com/ --scope=ran350
```
The output is expected to be `Ran350`

## registe the registry to npm command
```sh
npm config set @ran350:registry https://npm.pkg.github.com/
```

## Publish
```sh
npm publish
```

# Install
## Add the Other Project
```sh
yarn add @ran350/make10
```

If it gives the error, `error https://npm.pkg.github.com/download/@ran350/make10/(VERSION)/(HASH): Integrity checked failed for "@ra350/make10" (none of the specified algorithms are supported)`, run the following command.
```sh
yarn add @ran350/make10 --update-checksums
```

# Reference
[npmパッケージをGitHubで公開する - Qiita]()