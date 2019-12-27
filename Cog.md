# Table of Contents
* [Installation](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Cog#installation)
  * [References](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Cog#references)
* [Components](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Cog#components)
  * [Relays](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Cog#relays)
  * [Users](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Cog#users)
* [Operations](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Cog#operations)
  * [Bundles](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Cog#bundles)
  * [Relays](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Cog#relays-1)
* [Procedures](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Cog#procedures)
  * [Manage Bundles](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Cog#manage-bundles)
  * [Manage Tokens](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Cog#manage-tokens)
  * [Manage Triggers](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Cog#manage-triggers)

[Cog](https://github.com/operable/cog) is a sophisticated chatbot featuring command pipes for Unix-style commands.

# Installation
## Architecture
![Cog Architecture](http://cog-book.operable.io/_images/Operable_Diagram_CogArchitecture.png)

## References
At this time a fairly comprehensive guide to installing on Kubernetes on AWS is located [here](https://gist.github.com/so0k/f4308160a9a2e749aa0b90715288e08b).

# Components
## Relays
[Relays](http://cog-book.operable.io/sections/installing_and_managing_relays.html) are how Cog actually performs various functions.  Commands are sent down to be executed by the relays and in most cases you will want a relay also on the Cog master or in the same cluster as one.

Relays are also required to be installed via interactive command line on the master with `cogctl`.  This seems to be for security reasons.

## Users
A user is an account created within Cog that can be associated by is not required to be with the actual chat interface.  Direct user creation can only be performed via interactive command line on the master with `cogctl`.  This seems to be for security reasons.

# Operations
## Commands
Most commands are formed from [Command Bundles](http://cog-book.operable.io/sections/commands_and_bundles.html).  While specifying the command in `[bundle]:[command]` format is not required it helps with disambiguation in case multiple bundles provide commands of the same name.  For this reason in this section they will be listed in this format.

* __Get help for a command bundle:__ `help [bundle]`
* __Get help for a command:__ `help [bundle]:[command]`

## Bundles
[Command Bundles](http://cog-book.operable.io/sections/commands_and_bundles.html) can be directly managed from the Cog master instance with `cogctl`.
* __Install:__ `cogctl bundle install config.yaml`
* __Load Dynamic Configuration:__ `cogctl bundle config create [bundle] dynamic_configuration.yaml`
* __Enable:__ `cogctl bundle enable [bundle] [version]`
* __Disable:__ `cogctl bundle disable [bundle] [version]`
* __Assign:__ `cogctl relay-group assign [relay group] [bundle]`
* __Uninstall:__ `cogctl bundle uninstall [bundle] [version]`

## Relays
Relays are put into Relay Groups for high availability and command bundle separation.  They can be managed with the following commands.
* __Create a relay group:__ `cogctl relay-group create [group]`
* __Add members:__ `cogctl relay-group add [group] [relay]`
* __Remove members:__ `cogctl relay-group remove [group] [relay]`
* __Viewing a relay group:__ `cogctl relay-group info [group]`

# Procedures
## Manage Bundles
__Installation__
```
cogctl bundle install config.yaml
cogctl bundle config create [bundle] dynamic_configuration.yaml
cogctl bundle enable [bundle] [version]
cogctl relay-group assign [relay group] [bundle]
```

## Manage Tokens
Some Cog operations will require a token.
* __Creation:__ from the Master CLI use `cogctl token`.

## Manage Triggers
* __Creation:__ from the chat use the `operable` command bundle to create a trigger.  Talking to your bot, issue commands in the form of:
```
trigger-create [trigger name]  [pipeline command] [options]
```

Example triggers are as follows:
```
trigger-create echo-test  'echo "Hi there, " $host ", says it needs your help." > chat://@slackuser' -d "Get admin's attention when a system is down" -u cogbotuser
trigger-create thing-happened-somewhere 'echo "Uh oh, something is down in " $body.location "!" > chat://#slackchannel' -d "Alert users in a channel from JSON" -u cogbotuser
```
* __Invocation:__ triggers are intended primarily to be called by API REST call.  If variables are required while it supports several methods it's recommended to use JSON variables if possible.  An example is as follows:

_trigger_:
```
trigger-create alert-a-channel 'echo "Hi there, " $body.cliuser " says " $body.usermessage > chat://#somechannel' -d "Says hello from JSON" -u cogbotuser
```

_invocation_:
```
curl --request POST \
  --url [value from `trigger-info alert-a-channel`] \
  --header 'content-type: application/json' \
  --data '{"cliuser":"some user","usermessage":"hello there"}'
```
