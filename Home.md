# Welcome to the PullDeploy Wiki!

## Purpose

Pulldeploy manages a repository of single-artifact application deployment packages, and
deploys and releases those packages on their target hosts.

* For a command line synopsis, see the [GoDoc Documentation](https://godoc.org/github.com/mredivo/pulldeploy).
* For installation, see the [[Installation Notes|Installation]].

## Principles of Operation

PullDeploy operates on the principle that an application server should be responsible for obtaining the current version of the application it serves, rather than depending on an outside agent to push code to it.

To achieve this, PullDeploy maintains a repository of versions of the application, and offers a set of command-line tools to manage this repository. The repository is monitored by a daemon running on the application servers, which responds to changes in repository state by putting them into effect locally.

### Terminology

|Term      |Definition|
|----------|-----------------------------------------------------------------|
|version   |An instance of an application at a point in its development arc|
|artifact  |A bundled instance of an application version, suitable for unpacking on an application server|
|repository|The place where PullDeploy keeps artifacts for subsequent access|
|upload    |The act of copying an artifact to the PullDeploy repository|
|deploy    |The act of copying an artifact to an application server and unpacking it|
|release   |The act of making a deployed version the active version|

### Client Application Requirements

* Must be rooted under a single directory
* Must be packaged into a single file, such as a TAR file
* Must be unpackable by the issuing of one command
* Must be operable via a "current" symlink to that directory
* Must be restartable by the issuing of one command

Within those constraints, all of the above is configurable. The `pulldeploy.yaml` configuration file has a section for defining artifact types, with the commands required to unpack them. Three flavors of tar (`.tar`, `.tar.gz`, `.tar.bz2`) are supported in the sample configuration.

### Server Filesystem Layout
