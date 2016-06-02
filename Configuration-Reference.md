# pulldeploy.yaml

`/etc/pulldeploy.yaml` is the main configuration file.

## accessmethod

The method used to access the repository storage. Currently, two methods are supported, though one is useful only for local testing.

|Setting|Description|
|-------|-----------|
|local  |Use local filesystem access to work with a local repository|
|s3     |Use Amazon S3 protocol to work with a repository in S3|

## artifacttypes

How to unpack various types of artifacts.

Each subkey defines an artifact type, and the list can be extended as desired. The subkeys have the following settings available:

|Setting  |Description|
|---------|-----------|
|extension|The filename extension used for uploaded and deployed artifacts|
|extract  |The command and related arguments used to unpack an artifact|

Example:

```
artifacttypes:
    tar:
        extension: "tar"
        extract:
            cmd: "/usr/bin/tar"
            args: [ "xpf", "#ARTIFACTPATH#", "-C", "#VERSIONDIR#" ]
```

The arguments support a small set of variable substitutions:

|Variable|Expansion|
|--------|---------|
|`#ARTIFACTPATH#`|The full path to where the fetched artifact has been written to disk|
|`#VERSIONDIR#`|The full path to the directory where extracted files should be written|

## loglevel

How much daemon activity to log. Valid values are:

* `debug`
* `info`
* `warn`
* `error`

## signaller

The means of waking up the daemon to act on changes in the repository.

Two ways are offered: polling on a timer, and direct notification via [Zookeeper](https://zookeeper.apache.org/).

|Setting|Description|
|-------|-----------|
|pollinterval|Seconds between repository polls|
|pollfallback|Seconds between repository polls when using Zookeeper|

The poll fallback is useful in case the application server somehow gets out of sync with the repository (manual intervention, etc.). It gives the daemon a chance to synchronize to the repository even in the absence of repository activity.

If the connection to Zookeeper is lost, the daemon reverts to the normal poll interval until connectivity is regained.

### zookeeper

|Setting |Description|
|--------|-----------|
|basenode|The Zookeeper path to the parent of the nodes used by PullDeploy|
|servers |An array of Zookeeper server names or IP addresses, in `host[:port]` format|

## storage

Where to find the repository. Each storage type has its own settings, all mandatory.

### local

|Setting |Description|
|--------|-----------|
|basedir |The full path to the top repository directory in the local filesystem|

### s3

|Setting  |Description|
|---------|-----------|
|awsregion|One of the valid AWS regions, e.g. `us-east-1`, `us-west-2`|
|bucket   |The bare name of the S3 bucket|
|prefix   |Leading S3 path elements to the top of the repository| 

# \<application_name\>.yaml

Each `/etc/pulldeploy.d/<application_name>.yaml` is a configuration file that describes a client application.

## artifacttype

## basedir

## description

## scripts

## secret

## user, group
