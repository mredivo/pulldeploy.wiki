# PullDeploy Command Reference

(In progress)

## help

`-h, help [<command>]`

Prints a list of the available commands, or prints the usage of a specific command.

## version

`-v, version`

Prints the version information compiled into the binary:

```
PullDeploy Version 0.1.0 built Thu May 26 13:01:34 PDT 2016 on Marcus-Redivos-MacBook-Pro.local by mredivo
```

## initrepo

`pulldeploy initrepo -app=<app>`

Creates the repository directory structure and a bare `index.json` in the repository storage area.

All leading directory elements (configured in pulldeploy.yaml) are created, plus a directory called `versions` for holding uploaded artifacts. An initialized repository has the following contents:

```
$PREFIX/$APPNAME/index.json
$PREFIX/$APPNAME/versions/
```

A repository may only be initialized once. If the command is repeated, it exits with an error.

## addenv

`pulldeploy addenv -app=<app> envname [envname envname ...]`

Adds a named environment to the repository for an application.

When the daemon is started, it tracks one (and only one) environment. All environment-specific management commands affect only the servers whose daemon is tracking that environment.

An environment may only be added once. If the command is repeated, it exits with an error.

## rmenv

`pulldeploy rmenv -app=<app> envname [envname envname ...]`

Removes a named environment from the repository for an application.

Note: This removes the named environments immediately, regardless of status.

## set

`pulldeploy set -app=<app> -env=<env> [-keep=n]`

Sets options that affect the repository.

### option: keep

The number of application versions to keep in the repository.

Setting the `keep` value updates the repository metadata, but does not delete any excess versions present. This will happen at the next `upload`.

## upload

`pulldeploy upload -app=<app> -version=<version> [-disabled] <file>`

Uploads a new version of an application to the repository.

The file in the repository is named according to the command-line arguments, with the extension determined by the artifact type. A second file containing an HMAC generated using the the secret in the application configuration is also uploaded. These files appear in the repository as follows:

```
$PREFIX/$APPNAME/index.json
$PREFIX/$APPNAME/versions
$PREFIX/$APPNAME/versions/$APPNAME-$VERSION.$EXTENSION
$PREFIX/$APPNAME/versions/$APPNAME-$VERSION.$EXTENSION.hmac
```

## enable

`pulldeploy enable -app=<app> -version=<version>`

## disable

`pulldeploy disable -app=<app> -version=<version>`

## purge

`pulldeploy purge -app=<app> -version=<version>`

## deploy

`pulldeploy deploy -app=<app> -version=<version> -env=<env>`

## release

`pulldeploy release -app=<app> -version=<version> -env=<env> [host1, host2, ...]`

## list

`pulldeploy list`

## status

`pulldeploy status -app=<app>`

## listhosts

`pulldeploy listhosts -app=<app> -env=<env>`

## daemon

`pulldeploy daemon -env=<env> [-logfile=<logfilename>]`
