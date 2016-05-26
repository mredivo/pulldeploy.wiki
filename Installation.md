# Installation Notes

PullDeploy is installed in two distinct ways:

* As a *daemon* on the application servers that use PullDeploy to deploy and release new versions
* As a *command-line utility* on the administrative machine(s) that upload files and direct PullDeploy operations

The administrative machines should use configurations identical to the ones on the respective application servers.

## Installing PullDeploy

Installation is the same on both the application servers and the administrative machines, with the exception that application servers should have an init script to control the daemon.

Only two files need to be installed: the pulldeploy binary, and its configuration file. Additionally, a directory to hold client application configurations is required.

|Name  |Owner|Perms|Location|Notes |
|------|-----|-----|--------|------|
|pulldeploy|root:root|0755|/usr/bin or /usr/local/bin|The executable|
|pulldeploy.yaml|root:root|0644|/etc|Non-writable by all but root|
|pulldeploy.d|root:root|0755|/etc|For client configurations|

### Additional for Application Servers

Like all Go daemons, the daemon should be run under [Daemonize](http://software.clapper.org/daemonize/). Sample *daemonize* command line:

```
/path/to/daemonize -p $PIDFILE \
  -e $LOGDIR/pulldeploy-stderr.log \
  -o $LOGDIR/pulldeploy-stdout.log \
  /path/to/pulldeploy daemon -env=production -logfile=$LOGDIR/pulldeploy.log
```

For log rotation, PullDeploy will re-open its log file on receipt of a SIGUSR1 signal.

Because in daemon mode PullDeploy executes commands found in its configuration files, these file must be owned by root, and must be writable only by root. If these conditions are not met, PullDeploy will refuse to execute these commands (rendering it useless).

There are up to three commands that will be executed in daemon mode for a given client application, corresponding to three lifecycle events:

|Event  |Purpose    |Configured In|
|-------|-----------|-------------|
|Extract|Unpack the artifact|pulldeploy.yaml|
|Post-Deploy|Custom actions after Extract|Client configuration|
|Post-Release|Custom actions after Release (app restart)|Client configuration|

See below for how to specify the commands that are executed.

## Configuring PullDeploy

## Configuring Client Applications