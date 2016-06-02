# Welcome to the PullDeploy Wiki!

## Purpose

Pulldeploy manages a repository of single-artifact application deployment packages, and
deploys and releases those packages on their target hosts.

* For a general description of how to use PullDeploy, see the [[Tutorial|Tutorial]].
* For a description of the configuration elements, see the [[Configuration Reference|Configuration Reference]]
* For a description of what each PullDeploy command does, see the [[Command Reference|Command Reference]].
* For installing, see the [[Installation Notes|Installation]].
* For source code documentation, see the [GoDoc Documentation](https://godoc.org/github.com/mredivo/pulldeploy).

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

### Application Server Filesystem Layout

The application can be unpacked anywhere in the file system (except `/`). The PullDeploy configuration for the application will specify a base directory, in which a directory will be created for the application.

For example, specifying a base directory of `/services` for the application `sample_app` will result in the following directory structure:

```
/services
/services/sample_app
/services/sample_app/artifact
/services/sample_app/current => /services/sample_app/release/$VERSION
/services/sample_app/release
/services/sample_app/release/$VERSION
```

* The "artifact" directory contains the files retrieved from the repository
* The "release" directory contains a directory for every version deployed
* The "current" symlink points to the currently active version

Additional directories may safely be created inside the application directory. For example, there may be a need to store non-version-specific configuration data; this could go into `/services/sample_app/shared/config`. PullDeploy will not touch such directories or their contents.

### Propagating Repository Updates

Commands issued on the administrative machine update the repository directly.

The daemon on the application servers needs to be aware of repository changes. There are two ways in which the changes can be observed:

* By polling the repository (at a configurable interval)
* By receiving direct, immediate notifications from [Zookeeper](https://zookeeper.apache.org/)

When polling, nothing happens on the server until the current polling interval expires. At expiry, the repository index is fetched from storage (in Amazon S3) and inspected for changes. If any changes have occurred, relevant ones are put into effect locally.

When using Zookeeper, every command that affects the state of the repository is communicated to the daemons directly and immediately. (For compatibility with polling, only signals are sent, not data.)

The two methods can be combined. In the configuration, a fallback polling interval can be set to back up the Zookeeper method. In the event of Zookeeper downtime, the daemon switches to the non-Zookeeper polling interval to maintain performance.

### Security

PullDeploy makes efforts to avoid malicious payloads.

#### Administrative Mode

* PullDeploy takes no actions on the local filesystem, other than to read configurations and artifacts for upload
* Access to the repository in S3 is conditional on having valid AWS credentials
* Uploaded artifacts are signed, using a secret that is shared with the daemon by having identical application configuration files

#### Daemon Mode

* When deployed artifacts are fetched, their HMAC is recalculated using the shared secret. If the calculated HMAC does not match the fetched HMAC, the artifact is not deployed
* If the configuration file `/etc/pulldeploy.yaml` is writable by anyone other than root, none of the commands in it will be executed (rendering it incapable of extracting the app from the artifact)
* If the application configuration files in `/etc/pulldeploy.d` are writable by anyone other than root, none of the commands in them will be executed (rendering it incapable of executing restart commands)
