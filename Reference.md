# PullDeploy Command Reference

(In progress)

## help

`-h, help [<command>]`

## version

`-v, version`

## initrepo

`pulldeploy initrepo -app=<app>`

## addenv

`pulldeploy addenv -app=<app> envname [envname envname ...]`

## rmenv

`pulldeploy rmenv -app=<app> envname [envname envname ...]`

## set

`pulldeploy set -app=<app> -env=<env> [-keep=n]`

## upload

`pulldeploy upload -app=<app> -version=<version> [-disabled] <file>`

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
