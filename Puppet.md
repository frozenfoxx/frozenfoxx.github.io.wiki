[Puppet](https://www.puppetlabs.com) is a configuration management tool.  It features pull-based configuration management, a Dynamic Standard Language (DSL), and extremely wide platform support.

# Table of Contents
* [Install](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#install)
  * [Linux](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#linux)
  * [Hiera](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#hiera)
* [Commands](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#commands)
  * [Hiera](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#hiera-1)
  * [Modules](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#modules)
  * [Notices](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#notices)
  * [Services](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#services)
  * [Templates](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#templates)
* [Procedures](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#procedures)
  * [Disconnect PuppetDB](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#disconnect-puppetdb)
* [Troubleshooting](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#troubleshooting)
  * [PuppetServer Does Not Issue New SSL Certificates](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#puppetserver-does-not-issue-new-ssl-certificates)
  * [PuppetServer Logs Not Being Removed](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#puppetserver-logs-not-being-removed)
  * [Puppet Packages Not Updating (Debian/Ubuntu)](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#puppet-packages-not-updating-debianubuntu)
  * [PuppetDB Doesn't Start (Heap Space)](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#puppetdb-doesnt-start-heap-space)
  * [PuppetDB Not Working](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Puppet#puppetdb-not-working)

# Install

## Linux
The most recent documentation can be retrieved [here](https://docs.puppet.com/puppet/latest/reference/install_linux.html).  It boils down to installing `puppet-agent`.  If this is to be a local, more simplistic install you may wish to disable the Puppet services at this time:
```
puppet resource service puppet ensure=stopped enable=false
puppet resource service pxp-agent ensure=stopped enable=false
puppet resource service mcollective ensure=stopped enable=false
```

## Hiera

### Setup
There are many ways to configure Hiera, this way has proved the most flexible and extendable to me.  In short, configure Hiera at `/etc/puppetlabs/puppet/hiera.yaml` for the master configuration, then provide a configuration that allows for node-specific overrides and multiple base cases.

__/etc/puppetlabs/puppet/hiera.yaml__

```
---
version:     5
defaults:
  datadir:   /etc/puppetlabs/puppet/data
  data_hash: yaml_data
hierarchy:
  - name:    "Per-node data (yaml version)"
    path:    "%{::environment}/nodes/%{trusted.certname}.yaml"

  - name:    "Common settings"
    paths:
      - "%{::environment}/puppetlabs.yaml"
      - "%{::environment}/management.yaml"
      - "%{::environment}/common.yaml"
```

__Final Setup__

```
$ mkdir -p /etc/puppetlabs/code/hieradata/production/nodes
$ touch /etc/puppetlabs/code/hieradata/production/common.yaml
$ touch /etc/puppetlabs/code/hieradata/production/management.yaml
$ touch /etc/puppetlabs/code/hieradata/production/puppetlabs.yaml
[Edit the above files to contain desired hieradata configuration as appropriate]
$ systemctl restart puppetserver
```

# Commands

## Hiera

* __Hiera key lookup:__ `puppet lookup [key]`
  * __Examples__
  * `puppet lookup  '[key]' --node '[node FQDN]' --environment '[branch]' --explain`
  * __Note:__ keys are of the form "module::value" or "module::submodule::value" like in Puppet code.

## Modules

* __Create a module:__ `puppet module generate [author handle]/[name]`

## Notices

* __Log a message:__ `puppet apply -e 'notice("Hello world!")'`
* __Log a message with a variable:__`puppet apply -e 'notice("Vardir is:  ${$settings::vardir}")'`

## PuppetDB

* __Recreate puppetdb:__ `su - postgres ; dropdb puppetdb ; createdb puppetdb; exit`
* __Log into puppetdb PostgreSQL DB:__ `su - puppetdb -s /bin/bash && psql ;[PostgreSQL] \c puppetdb`
* __List table sizes:__ Log into the puppetdb PostgreSQL instance, then `\d+`
* __List all nodes:__ Log into the puppetdb PostgreSQL, then `SELECT * FROM certnames;`

## Services

* __Control services:__ `puppet resource service [name] ensure=[running|stopped] enable=[true|false]`
* __Restart Puppet Agent:__ `puppet resource service puppet ensure=running enable=true`
* __Start a service:__  `puppet resource service [name] ensure=running`
* __Status of a service:__ `puppet resource service [name]`
* __Stop a service:__ `puppet resource service [name]`
* __Enable a service:__ `puppet resource service [name] enable=true`

## Templates
* __Verify template syntax:__ `erb -P -x -T '-' [template file] | ruby -c`

# Procedures

## Disconnect PuppetDB
Once PuppetDB is connected to a setup it's tightly coupled. However it __is__ possible to disconnect an existing PuppetDB from a Puppet installation with the following steps on the Puppet Server:

```
puppet resource service puppetdb ensure=stopped

# The following line assumes the puppet server configuration directory is
# /etc/puppetlabs/puppet (the default).
mv /etc/puppetlabs/puppet/routes.yaml /etc/puppetlabs/puppet/routes.yaml.backup

puppet config set --section master storeconfigs false
puppet config set --section main storeconfigs false

puppet resource service puppetserver ensure=stopped
puppet resource service puppetserver ensure=running
```

# Troubleshooting

## PuppetServer Does Not Issue New SSL Certificates
* __Problem:__  If you look in the `/var/log/puppetlabs/puppetserver/puppetserver.log` you will likely see a message resembling `java.lang.NumberFormatException: For input string: ""`.  This is usually caused by a disk space issue that's caused it to fail to update the `serial` file.  Digging into the stack trace you can see it's likely having an issue with this file.
* __Solution:__  first clear up disk space (the Puppet `reports` and `nodes`usually are the culprits) then check the `/etc/puppetlabs/puppet/ssl/ca/inventory.txt`.  In there you're going to grab the hex code of the last certificate issued (the source format will be *0x1234* but you just want to copy *1234*).  Open the `/etc/puppetlabs/puppet/ssl/ca/serial` file, insert the hex code into the file, save, and check to make sure its ownership is by the PuppetServer process (usually `puppet:puppet`).  Restart the PuppetServer, and request new certificates.

## PuppetServer Logs Not Being Removed
* __Problem:__ the log files for puppetserver are not being removed (usually in `/var/log/puppetlabs/puppetserver`).
* __Solution:__ add the following to the root crontab with `crontab -e` as `root` to remove logs older than a week:

```
0 * * * * find /var/log/puppetlabs/puppetserver -mtime +7 | xargs rm
```

## Puppet Packages Not Updating (Debian/Ubuntu)
* __Problem:__ if you do an apt-get update you receive that the key has expired.
* __Solution:__ update the APT signing key:

> wget -qO - http://apt.puppetlabs.com/pubkey.gpg | apt-key add -

## PuppetDB Doesn't Start (Heap Space)
* __Problem:__ when starting PuppetDB it may start momentarily, then in the `/var/log/puppetlabs/puppetdb/puppetdb-daemon.log` it is killed for out of `Java heap space`.  This usually is freshly after an upgrade and the database is too large for the migrations to happen normally.
* __Solution:__ destroying the `puppetdb` database and recreating it is quite effective.  Since the database is dynamically populated anyway this is usually the easiest solution.

```
root@puppetdbsystem$ puppet resource service puppetdb ensure=stopped
root@puppetdbsystem$ puppet resource package puppetdb ensure=latest
root@puppetdbsystem$ su - postgres
postgres@puppetdbsystem$ dropdb puppetdb ; createdb puppetdb; exit
root@puppetdbsystem$ puppet resource service puppetdb ensure=running
```

## PuppetDB Not Working
* __Problem:__ cannot run Puppet since PuppetServer complains about receiving an error from PuppetDB. This usually includes something like `Failed to execute '/pdb/query/v4/nodes/ masternode.company.com/facts` and some talk about port `8140` not functioning.
* __Solution:__ this error is indicating that there's an issue communicating with PuppetDB from PuppetServer. There are a number of things that can cause this, try the following:
  * Make sure that the PostgreSQL database is running. During upgrades there may be multiple versions of PostgreSQL installed which will mean you need to force the older versions to stop and restart the service for the newer version.
