# Preparation
## Version
Update the `version` info in `package.json`.

## Build
```sh
yarn install
yarn test
yarn build
```

# Publish
## Personal Access Token
Get the token with authority on `repo` & `write:packages` from [here](https://github.com/settings/tokens)

## Login GitHub with npm command
```sh
npm login --registry=https://npm.pkg.github.com/ --scope=ran350
> Username: ran350
> Password: (Enter Parsonal Access Token)
> Email: *@gmail.com
```

If you want to confirm that it was successful, run the following command.
```sh
npm whoami --registry=https://npm.pkg.github.com/ --scope=ran350
```
The output is expected to be `Ran350`.

## Register the registry
```sh
npm config set @ran350:registry https://npm.pkg.github.com/
```

## Publish
```sh
npm publish
```

# Reference
[npmパッケージをGitHubで公開する - Qiita](https://qiita.com/walk8243/items/15316de6a14694fe0cc8)