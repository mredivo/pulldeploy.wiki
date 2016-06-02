# Installation Notes

## Quick Summary

* Install pulldeploy binary into `/usr/bin` or `/usr/local/bin`
* Install and tailor `/etc/pulldeploy.yaml`
* Export AWS credentials to the environment as `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`
* Install client application configurations into `/etc/polldeploy.d`
* On application servers, start pulldeploy as a daemon

## Overview

PullDeploy is installed in two distinct ways:

* As a *daemon* on the application servers that use PullDeploy to deploy and release new versions
* As a *command-line utility* on the administrative machine(s) that upload files and direct PullDeploy operations

The administrative machines should use configurations identical to the ones on the respective application servers.

PullDeploy can use [Zookeeper](https://zookeeper.apache.org/) as a synchronizing mechanism, and to report active server information back to the administrative machines. With Zookeeper, daemons receive immediate notification of deploy and release activity; without it, they rely on polling.

## Installing PullDeploy

Installation is the same on both the application servers and the administrative machines, with the exception that application servers should have an init script to control the daemon.

Only two files need to be installed: the pulldeploy binary, and its configuration file. Additionally, a directory to hold client application configurations is required.

|Name  |Owner|Perms|Location|Notes |
|------|-----|-----|--------|------|
|pulldeploy|root:root|0755|/usr/bin or /usr/local/bin|The executable|
|pulldeploy.yaml|root:root|0644|/etc|Non-writable by all but root|
|pulldeploy.d|root:root|0755|/etc|For client configurations|

### Repository Storage

Repository access can be by various different methods. Currently supported, or under consideration:

* Local file system (only useful for development)
* Amazon S3
* scp (under consideration; would make a non-Amazon solution possible)

AWS credentials are installed by exporting them to the environment:

```
export AWS_ACCESS_KEY_ID=<your_access_key>
export AWS_SECRET_ACCESS_KEY=<your_secret>
```

### Additional for Application Servers

Like all Go daemons, the daemon should be run under [Daemonize](http://software.clapper.org/daemonize/). Sample *daemonize* command line:

```
/path/to/daemonize -p $PIDFILE \
  -e $LOGDIR/pulldeploy-stderr.log \
  -o $LOGDIR/pulldeploy-stdout.log \
  /path/to/pulldeploy daemon -env=production -logfile=$LOGDIR/pulldeploy.log
```

For log rotation, PullDeploy will re-open its log file on receipt of a SIGUSR1 signal.

Because in daemon mode PullDeploy executes commands found in its configuration files, these files must be owned by root, and must be writable only by root. If these conditions are not met, PullDeploy will refuse to execute the commands (rendering it useless).

There are up to three commands that will be executed in daemon mode for a given client application, corresponding to three lifecycle events:

|Event  |Purpose    |Configured In|
|-------|-----------|-------------|
|Extract|Unpack the artifact|pulldeploy.yaml|
|Post-Deploy|Custom actions after Extract|Client configuration|
|Post-Release|Custom actions after Release (app restart)|Client configuration|

See below for how to specify the commands that are executed, and also see the [[Configuration Reference|Configuration Reference]].

### Running as non-root

The PullDeploy daemon normally runs as root, but can run as a non-root user. The differences:

* Deployed file ownership information is ignored, and no ownership changes are attempted
* Ownership and writability of configuration files is not checked
* Some means of letting a non-privileged user restart applications must be provided

## Configuring PullDeploy

Below is an annotated example **/etc/pulldeploy.yaml**:

```
# PullDeploy Configuration file

# How much to log: debug|info|warn|error
loglevel: "info"

# Which storage access method to use: "local" (for testing), "s3"
accessmethod: "s3"

storage:
    local:
        basedir: "/Users/me/pdrepo/"
    s3:
        awsregion: "us-east-1"
        bucket: "mycompany-pulldeploy"
        prefix: "pulldeploy"

signaller:
    pollinterval: 60    # Seconds between repository polls when not using Zookeeper
    pollfallback: 300   # Seconds between repository polls when Zookeeper is available
    zookeeper:
        basenode: "/pulldeploy" # The path to the parent of all Zookeeper nodes
        servers:                # Zookeeper servers: array of host[:port]
            - "127.0.0.1:2181"

artifacttypes:
    tar:
        extension: "tar"
        extract:
            cmd: "/bin/tar"
            args: [ "xpf", "#ARTIFACTPATH#", "-C", "#VERSIONDIR#" ]
    tgz:
        extension: "tar.gz"
        extract:
            cmd: "/bin/tar"
            args: [ "zxpf", "#ARTIFACTPATH#", "-C", "#VERSIONDIR#" ]
    tbz2:
        extension: "tar.bz2"
        extract:
            cmd: "/bin/tar"
            args: [ "jxpf", "#ARTIFACTPATH#", "-C", "#VERSIONDIR#" ]
    rpm:
        extension: "rpm"
        extract:
            cmd: ""
            args:
```

See also: [[Configuration Reference|Configuration Reference]]

## Configuring Client Applications

Client applications take their name from the name of their configuration file in /etc/pulldeploy.d.

If the following YAML is placed into **/etc/pulldeploy.d/sample_app.yaml**, the client application will be know to PullDeploy as **sample_app**:

```
description: "Sample Application"
secret: "2fe52f3a6b4cff75495c8b1575d6d274"
artifacttype: "tgz"
basedir: "/services"
user: "nobody"
group: "nobody"
scripts:
    postdeploy:
        cmd: ""
        args:
    postrelease:
        cmd: "/etc/init.d/sample_app"
        args: [ "restart" ]
```

When this application is deployed, the deployed files will end up under */services/sample_app/*.

**NOTE:** It is important that *sample_app.yaml* **is the same** on both the administrative machine(s) and the application servers.

See also: [[Configuration Reference|Configuration Reference]]
