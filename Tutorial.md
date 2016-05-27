# Using PullDeploy

This tutorial is a step-by-step walk-through of releasing the first two versions of an application.

It is assumed that PullDeploy is already correctly installed and configured on both the administrative machine (where the management commands are executed), and on the application server (to be provisioned with the application).

## Create a Client Application Configuration

The first thing needed is a client application configuration. It must be created, and then installed under `/etc/pulldeploy.d/` on each machine. On the application servers, it is important that the file is owned by root, and is not world writable (PullDeploy will refuse to run commands).

Applications are known to PullDeploy by the name of their client application configuration file. For this tutorial, we will call our apllication `sample_app`, and store its configuration in `sample_app.yaml`. It looks like this:

```
description: "Sample Application"
secret: "2fe52f3a6b4cff75495c8b1575d6d274" # Used to generate artifact HMACs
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

Install this file on each machine as `/etc/pulldeploy.d/sample_app/yaml`.

(This configuration file will normally be installed as part of the application server provisioning process.)

## Initialize the PullDeploy Repository

Before it can be used, the repository index structure must be created. This is done as follows:

```
$ # Is the configuration installed?
$ pulldeploy list
sample_app
    Description : Sample Application
    Secret      : 2fe52f3a6b4cff75495c8b1575d6d274
    BaseDir     : /services
    User        : nobody
    Group       : nobody

$ # Initialize the repository
$ pulldeploy initrepo -app=sample_app

$ # Inspect it
$ pulldeploy status -app=sample_app
Sample Application ("sample_app") Status:
    Uploaded Versions:
$
```

## Define the Operating Environments

PullDeploy supports running different versions of the application on different sets of hosts. These sets are known as "environments".

For our tutorial, we will define two environments, "staging" and "production":

```
$ pulldeploy addenv -app=sample_app staging production

$ pulldeploy status -app=sample_app
Sample Application ("sample_app") Status:
  production:
    Keep:  5 Current Version: "" Prior Version: ""
  staging:
    Keep:  5 Current Version: "" Prior Version: ""
    Uploaded Versions:
$
```