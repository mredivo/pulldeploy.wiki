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

Sets the `enabled` state (the default) of an uploaded version.

In the `enabled` state, a version is eligible for release.

## disable

`pulldeploy disable -app=<app> -version=<version>`

Unsets the `enabled` state of an uploaded version.

When disabled, a version cannot be made active by using the `release` command.

## purge

`pulldeploy purge -app=<app> -version=<version>`

(Not yet implemented.)

## deploy

`pulldeploy deploy -app=<app> -version=<version> -env=<env>`

Causes copying of an artifact to the application servers monitoring the named environment for the named application.

If the artifact requires unpacking, the command specified for its artifact type in `pulldeploy.yaml` is executed to unpack it into the version-specific directory.

If a post-deploy command is specified in the applications's configuration under `/etc/pulldeploy.d/`, that command will be executed.

Note: If the daemon is running as root, the related configuration files must be writable only by root for command execution to proceed.

The directory structure for deployed applications is as follows:

```
$BASEDIR/$APPNAME/artifact/$APPNAME-$VERSION.$EXTENSION
$BASEDIR/$APPNAME/artifact/$APPNAME-$VERSION.$EXTENSION.hmac
$BASEDIR/$APPNAME/release/$VERSION/ (unpacked files)
```

## release

`pulldeploy release -app=<app> -version=<version> -env=<env> [host1, host2, ...]`

Note: If the daemon is running as root, the related configuration file must be writable only by root for command execution to proceed.

Causes creation of a symbolic link named `current` to point to the directory where the version was deployed.

If a post-release command is specified in the applications's configuration under `/etc/pulldeploy.d/`, that command will be executed. This will normally be a command that stops the application and restarts it.

The directory structure for released applications is as follows:

```
$BASEDIR/$APPNAME/artifact
$BASEDIR/$APPNAME/current -> $BASEDIR/$APPNAME/release/$VERSION
$BASEDIR/$APPNAME/release/$VERSION (unpacked files)
```

## list

`pulldeploy list`

Prints the list of applications configured locally in `/etc/polldeploy.d/`.

Sample output:

```
$ pulldeploy list
sample_app
    Description : Sample Application
    Secret      : 2fe52f3a6b4cff75495c8b1575d6d274
    BaseDir     : /var/apps
    User        : nobody
    Group       : nobody
```

## status

`pulldeploy status -app=<app>`

Prints the status and activity history of the named application.

Sample output:
```
$ pulldeploy status -app=sample_app
Sample Application ("sample_app") Status:
  production:
    Keep:  5 Current Version: "1.0.2" Prior Version: "1.0.1"
    Deploy History:
      1.0.2 on Fri, 27 May 2016 13:29:01 PDT
      1.0.1 on Fri, 27 May 2016 13:22:53 PDT
    Release History:
      1.0.2 on Fri, 27 May 2016 13:29:22 PDT
      1.0.1 on Fri, 27 May 2016 13:23:08 PDT
  staging:
    Keep:  5 Current Version: "1.0.2" Prior Version: "1.0.1"
    Deploy History:
      1.0.3 on Fri, 27 May 2016 13:49:04 PDT
      1.0.2 on Fri, 27 May 2016 13:28:50 PDT
      1.0.1 on Fri, 27 May 2016 13:17:15 PDT
    Release History:
      1.0.2 on Mon, 30 May 2016 11:40:10 PDT
      1.0.1 on Mon, 30 May 2016 11:39:59 PDT
      1.0.2 on Fri, 27 May 2016 13:29:14 PDT
      1.0.1 on Fri, 27 May 2016 13:20:19 PDT
  Uploaded Versions:
      1.0.3 on Fri, 27 May 2016 13:48:53 PDT  Released: yes  DISABLED
      1.0.2 on Fri, 27 May 2016 13:28:29 PDT  Released: yes
      1.0.1 on Fri, 27 May 2016 13:15:52 PDT  Released: yes
```

## listhosts

`pulldeploy listhosts -app=<app> -env=<env>`

Prints a list of all the hosts monitoring the named environment fo the named application.

Each line of the output shows a hostname, the version of the application it is running, and all the versions deployed to that host and available for release.

Sample output:

```
$ pulldeploy listhosts -app=sample_app -env=staging
Registered "sample_app" hosts in "staging"
   Host: "staging-sample_app-web-01" Version: "1.0.2" Deployed: 1.0.1, 1.0.2
   Host: "staging-sample_app-web-02" Version: "1.0.2" Deployed: 1.0.1, 1.0.2
2 hosts
```

Note: `listshosts` requires [Zookeeper](https://zookeeper.apache.org/).

## daemon

`pulldeploy daemon -env=<env> [-logfile=<logfilename>]`

Monitors the state of the repository and reflects all changes to the local host.

It does this for each application configuration file in `/etc/pulldeploy.d/` that has an environment whose name matches the one given on the command line.

The logfile argument specifies the path to a file to which daemon activity is logged. If not supplied, logging is done to `stdout`.

To support log rotation, on SIGUSR1 the daemon will close the logfile and re-open it.