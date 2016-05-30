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

Install this file on each machine as `/etc/pulldeploy.d/sample_app.yaml`.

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

`sample_app` is now ready for the normal cycle of deploying and releasing new versions.

## Step Through the Version Life Cycle

To start this cycle, your application should be packaged in a single file. According to the configuration of `sample_app` above, PullDeploy expects `sample_app` artifacts to gzipped TAR archives.

In summary, we want to:

* Upload the current artifact
* Deploy it to `staging`
* Release it in `staging`
* Deploy it to `production`
* Release it in `production`

The following series of commands are used to achieve this (`status` commands are inserted for expository purposes):

```
$ pulldeploy upload -app=sample_app -version=1.0.1 sample_app.tar.gz
$ pulldeploy deploy -app=sample_app -version=1.0.1 -env=staging
$ pulldeploy status -app=sample_app
Sample Application ("sample_app") Status:
  production:
    Keep:  5 Current Version: "" Prior Version: ""
  staging:
    Keep:  5 Current Version: "" Prior Version: ""
    Deploy History:
      1.0.1 on Fri, 27 May 2016 13:17:15 PDT
    Uploaded Versions:
      1.0.1 on Fri, 27 May 2016 13:15:52 PDT  Released: no
$
```

Once all the application servers have the code installed, it may be released:

```
$ pulldeploy release -app=sample_app -version=1.0.1 -env=staging
$ pulldeploy status -app=sample_app
Sample Application ("sample_app") Status:
  production:
    Keep:  5 Current Version: "" Prior Version: ""
  staging:
    Keep:  5 Current Version: "1.0.1" Prior Version: ""
    Deploy History:
      1.0.1 on Fri, 27 May 2016 13:17:15 PDT
    Release History:
      1.0.1 on Fri, 27 May 2016 13:20:19 PDT
    Uploaded Versions:
      1.0.1 on Fri, 27 May 2016 13:15:52 PDT  Released: yes
$
```

Version 1.0.1 of the application is now running in `staging`. Once satisfied with the operation of the application in `staging`, it can be pushed to `production` as follows:

```
$ pulldeploy deploy -app=sample_app -version=1.0.1 -env=production
$ pulldeploy release -app=sample_app -version=1.0.1 -env=production
$ pulldeploy status -app=sample_app
Sample Application ("sample_app") Status:
  production:
    Keep:  5 Current Version: "1.0.1" Prior Version: ""
    Deploy History:
      1.0.1 on Fri, 27 May 2016 13:22:53 PDT
    Release History:
      1.0.1 on Fri, 27 May 2016 13:23:08 PDT
  staging:
    Keep:  5 Current Version: "1.0.1" Prior Version: ""
    Deploy History:
      1.0.1 on Fri, 27 May 2016 13:17:15 PDT
    Release History:
      1.0.1 on Fri, 27 May 2016 13:20:19 PDT
    Uploaded Versions:
      1.0.1 on Fri, 27 May 2016 13:15:52 PDT  Released: yes
$
```

To release the next version, follow the same process, using the next version name/number:

```
$ pulldeploy upload -app=sample_app -version=1.0.2 sample_app.tar.gz
$ pulldeploy deploy -app=sample_app -version=1.0.2 -env=staging
$ pulldeploy release -app=sample_app -version=1.0.2 -env=staging
$ pulldeploy deploy -app=sample_app -version=1.0.2 -env=production
$ pulldeploy release -app=sample_app -version=1.0.2 -env=production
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
      1.0.2 on Fri, 27 May 2016 13:28:50 PDT
      1.0.1 on Fri, 27 May 2016 13:17:15 PDT
    Release History:
      1.0.2 on Fri, 27 May 2016 13:29:14 PDT
      1.0.1 on Fri, 27 May 2016 13:20:19 PDT
    Uploaded Versions:
      1.0.2 on Fri, 27 May 2016 13:28:29 PDT  Released: yes
      1.0.1 on Fri, 27 May 2016 13:15:52 PDT  Released: yes
$
```

If you have access to a [Zookeeper](https://zookeeper.apache.org/) installation, you can configure PullDeploy to use it. This makes the `listhosts` command available:

```
$ pulldeploy listhosts -app=sample_app -env=staging
Registered "sample_app" hosts in "staging"
   Host: "staging-sample_app-web-01" Version: "1.0.2" Deployed: 1.0.1, 1.0.2
   Host: "staging-sample_app-web-02" Version: "1.0.2" Deployed: 1.0.1, 1.0.2
2 hosts
$
```

## Release to a Server Subset

It is often desirable to release a version to a subset of your application fleet. PullDeploy supports this on the `release` command, by accepting an optional list of hostnames. The following set of commands will preview version "1.0.3" on "staging-sample_app-web-02":

```
$ pulldeploy upload -app=sample_app -version=1.0.3 sample_app.tar.gz
$ pulldeploy deploy -app=sample_app -version=1.0.3 -env=staging
$ pulldeploy release -app=sample_app -version=1.0.3 -env=staging staging-sample_app-web-02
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
    Keep:  5 Current Version: "1.0.2" Prior Version: "1.0.1" Preview Version: "1.0.3"
      Preview Hosts:
        staging-sample_app-web-02
    Deploy History:
      1.0.3 on Fri, 27 May 2016 13:49:04 PDT
      1.0.2 on Fri, 27 May 2016 13:28:50 PDT
      1.0.1 on Fri, 27 May 2016 13:17:15 PDT
    Release History:
      1.0.2 on Fri, 27 May 2016 13:29:14 PDT
      1.0.1 on Fri, 27 May 2016 13:20:19 PDT
    Uploaded Versions:
      1.0.3 on Fri, 27 May 2016 13:48:53 PDT  Released: yes
      1.0.2 on Fri, 27 May 2016 13:28:29 PDT  Released: yes
      1.0.1 on Fri, 27 May 2016 13:15:52 PDT  Released: yes

$ pulldeploy listhosts -app=sample_app -env=staging
Registered "sample_app" hosts in "staging"
   Host: "staging-sample_app-web-01" Version: "1.0.2" Deployed: 1.0.1, 1.0.2, 1.0.3
   Host: "staging-sample_app-web-02" Version: "1.0.3" Deployed: 1.0.1, 1.0.2, 1.0.3
2 hosts
$
```

The "1.0.3" preview can be disposed of in two ways:

* General release: Execute the `release` command again for "1.0.3", without any preview hosts
* Rollback: Execute the `release` command again for the non-preview version "1.0.2"

In the general release case, all servers move to version "1.0.3". In the rollback case, only the preview server is affected.

## Disable a Version

If a version proves to be defective in some way and should not be available for release, it can be disabled.

Disabling does not affect any servers running the disabled version, it simply makes it unavailable to be released to any additional machines. Once a server releases a different version, it cannot go back to a disabled version.

```
$ # Roll back, and disable version 1.0.3
$ pulldeploy release -app=sample_app -version=1.0.2 -env=staging
$ pulldeploy disable -app=sample_app -version=1.0.3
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
      1.0.2 on Fri, 27 May 2016 13:29:14 PDT
      1.0.1 on Fri, 27 May 2016 13:20:19 PDT
    Uploaded Versions:
      1.0.3 on Fri, 27 May 2016 13:48:53 PDT  Released: yes  DISABLED
      1.0.2 on Fri, 27 May 2016 13:28:29 PDT  Released: yes
      1.0.1 on Fri, 27 May 2016 13:15:52 PDT  Released: yes

$ pulldeploy listhosts -app=sample_app -env=staging
Registered "sample_app" hosts in "staging"
   Host: "staging-sample_app-web-01" Version: "1.0.2" Deployed: 1.0.1, 1.0.2, 1.0.3
   Host: "staging-sample_app-web-02" Version: "1.0.2" Deployed: 1.0.1, 1.0.2, 1.0.3
2 hosts

$ pulldeploy release -app=sample_app -version=1.0.3 -env=staging
release: version "1.0.3" has been disabled
$
```
