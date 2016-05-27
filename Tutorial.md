# Using PullDeploy

This tutorial is a step-by-step walk-through of releasing the first two versions of an application.

It is assumed that PullDeploy is already correctly installed and configured on both the administrative machine (where the management commands are executed), and on the application server (to be provisioned with the application).

## Create a Client Application Configuration

The first thing needed is a client application configuration. It must be created, and then installed under `/etc/pulldeploy.d/` on each machine. On the application servers, it is important that the file is owned by root, and is not world writable (PullDeploy will refuse to run commands).

Applications are known to PullDeploy by the name of their client application configuration file. For this tutorial, we will call our apllication `sampleapp`, and store its configuration in `sampleapp.yaml`. It looks like this:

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
        cmd: "/etc/init.d/sampleapp"
        args: [ "restart" ]
```