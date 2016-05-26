# Installation Notes

PullDeploy is installed in two distinct ways:

* As a *daemon* on the application servers that use PullDeploy to deploy and release new versions
* As a *command-line utility* on the administrative machine(s) that upload files and direct PullDeploy operations

The administrative machines should use configurations identical to the ones on the application servers.

## Installing PullDeploy

Only two files need to be installed: the pulldeploy binary, and its configuration file.

|File  |Owner|Perms|Location|
|------|-----|-----|--------|
|pulldeploy|root:root|0755|/usr/bin or /usr/local/bin|
|pulldeploy.yaml|root:root|0644|/etc|

## Configuring PullDeploy

## Configuring Client Applications