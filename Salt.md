# Table of Contents
* [Overview](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Salt#overview)
* [Installation](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Salt#installation)
  * [Salt-Master](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Salt#salt-master)
  * [Salt-API](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Salt#salt-api)
  * [Minion](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Salt#salt-minion)
* [Grains](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Salt#grains)
* [Salt Commands](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Salt#salt-commands)
  * [Which `salt`?](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Salt#which-salt)
  * [Information](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Salt#information)
  * [Modification](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Salt#modification)
  * [Configuration Management](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Salt#configuration-management)
  * [Orchestration](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Salt#orchestration)
* [Troubleshooting](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Salt#troubleshooting)

# Overview
Salt is a configuration management and orchestration tool.  Descended from CFengine like Puppet and Chef, it's written in Python and has many features that make it simple to deploy and use.

# Installation
Detailed installation instructions are available at [https://repo.saltstack.com/](https://repo.saltstack.com/).  The following instructions are meant as a companion to those instructions.

## Salt-Master
* Install the `salt-master`, `salt-minion`, and optionally `salt-cloud` and `salt-api` packages.
* Edit the `/etc/salt/master` parameters file.  Include/update the following suggested values:

```
interface: 0.0.0.0
timeout: 30
worker_threads: 10
file_roots:
  base:
    - /srv/salt
hash_type: sha256
top_file_merging_strategy: same
fileserver_backend:
  - roots
log_level_logfile: debug
```

* Restart the `salt-master` service (on SystemD systems, `systemctl restart salt-master`).

## Salt-API
* Install the `salt-api` package.
* Ensure `pip` is installed (guide is [here](https://packaging.python.org/installing/#install-pip-setuptools-and-wheel)).
* Install PyOpenSSL and CherryPy (`pip install cherrypy pyopenssl`).
* Add a user to the system to execute commands on the Salt Master's behalf (referred to as [apiuser] below, something clever is recommended).
* Generate a self-signed certificate and key and link those.
  * `ln -s /path/to/signedcert.crt /etc/ssl/certs/salt-api.crt`
  * `ln -s /path/to/signedcert.key /etc/ssl/private/salt-api.key`
* Edit the `/etc/salt/master` and add these lines:

```
external_auth:
  pam:
    [apiuser]:
      - .*
      - '@runner'
      - '@wheel'

rest_cherrypy:
  port: 9090
  ssl_crt: /etc/ssl/certs/salt-api.crt
  ssl_key: /etc/ssl/private/salt-api.key
  debug: True
  disable_ssl: False
```

* Restart `salt-api`.

## Salt-Minion
* Install the `salt-minion` package on the target system.
* Edit the `/etc/salt/minion` parameters file.  Include/update the following suggested values:

```
master: [hostname of salt master]
hash_type: sha256
id: [hostname]
log_level: info
```

* Restart the `salt-minion` service (on SystemD systems, `systemctl restart salt-minion`).

# Grains
Grains are static values stored locally on a minion (typically in `/etc/salt/grains`).  They can be modified from the saltmaster and need to be resynchronized upon change.  In some cases, it may be necessary to restart the `salt-minion` process to get it to re-read those values set.

# Salt Commands

## Which `salt`?
Salt has many different commands that are executed under different circumstances.  Unless explicitly noted I this page will default to specifying `salt` and assume you are running on a master but you may need to substitute that command with one of these under certain circumstances.
* `salt`:  __MASTER ONLY__, executes commands across minions from the master ([Source](https://docs.saltstack.com/en/latest/ref/cli/salt.html)).
* `salt-call`: run module functions locally on a minion instead of executing them from the master ([Source](https://docs.saltstack.com/en/latest/ref/cli/salt-call.html)).
* `salt-run`:  __MASTER ONLY__, frontend command for executing Salt Runners ([Source](https://docs.saltstack.com/en/latest/ref/cli/salt-run.html)).
* `salt-master`:  __MASTER ONLY__, controls minions ([Source](https://docs.saltstack.com/en/latest/ref/cli/salt-master.html)).
* `salt-minion`: pulls commands from the central Salt master and replies with the results of said commands ([Source](https://docs.saltstack.com/en/latest/ref/cli/salt-minion.html))

## Information
* __List all:__ `salt-call grains.items`
* __List one section:__ `salt-call grains.get [section]`
  * __Examples__
  * `salt-call grains.get ip_interfaces`:  list all IP interfaces.
* __Show Compiled States:__ `salt [target] state.show_sls`
  * __Examples__
  * `salt 'somefqdn' state.show_sls saltenv=cogbot pillarenv=cogbot`:  shows the compiled states to be run on `somefqdn` using the `cogbot` states and pillars.
* __Show Active Background Jobs:__ `salt-run jobs.active`

## Modification
* __Accept a new minion's key:__ `salt-key -a [minionid]`
* __Set a grain:__ `salt-call [minion id] grains.set [grain] [value]`
  * __Examples__
  * `salt-call 'some.box.id' grains.set roles '[kubernetes-pool]'`
* __Synchronize grains:__ `salt-call [minion id] saltutil.sync_grains`

## Configuration Management
All commands are assumed to be run from the Salt Master as __root__ or whatever user it is configured as.

* __Apply States:__ `salt '*' state.apply`
* __Apply a Specific State:__ `salt '*' state.apply <state, i.e. vim>`
* __Dryrun or Test States:__ `salt '*' state.apply test=True`
* __Apply States and Pillars From an Alternate Environment:__ `salt '*' state.apply saltenv=[environment] pillarenv=[environment]`
* __See States to be Applied:__  `salt '*' state.show_highstate`
* __View a Top File:__ `state.show_top`
* __List Versions of Installed Modules in Salt:__ `salt-call --versions-report`
* __Refresh Pillar Data:__ `salt '*' saltutil.refresh_pillar`

## Orchestration
All commands are assumed to be run from the Salt Master as __root__ or whatever user it is configured as.

* __Check Minion IPs:__ `salt '*' network.ip_addrs`
* __Check Minion IP on an Interface:__ `salt '*' network.interface_ip <interface, i.e. eth0>`
* __Create a Self-Signed Certificate:__ `C=[Country] ST=[State] L=[Locality] O='[Organization]' OU='[Organizational Unit]' CN='[FQDN]'`
* __List All Keys:__ `salt-key -L`
* __Pull Docker Image:__ `salt "*" dockerng.pull ubuntu`
* __Run a Docker Image:__ `salt "*" dockerng.running ubuntu`
* __Run a Command:__ `salt '*' cmd.run '<command to send>'`

# Troubleshooting
* __Problem:__  Salt dumps with a stacktrace including, *KeyError: 'saltutil.is_running'*.  Seems related to Issue [#28274](https://github.com/saltstack/salt/issues/28274).
* __Solution:__  on relevant Salt systems restart the salt-minion service.  To restart in bulk, try, `salt '*' cmd.run "killall -9 salt-minion; service salt-minion start"`
* __Problem:__ Salt is not recognizing Python modules on the system.
* __Solution:__ run the following command, `salt '*' saltutil.refresh_modules`
