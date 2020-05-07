MacOS is a UNIX operating system owned by Apple.

# Table of Contents
* [Commands](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/MacOS-Administration#commands)
* [Procedures](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/MacOS-Administration#procedures)
  * [Add/Remove Login Items from a User](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/MacOS-Administration#addremove-login-items-from-a-user)
  * [Change a Hostname](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/MacOS-Administration#change-a-hostname)
  * [Check if Packet Filter is Enabled](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/MacOS-Administration#check-if-packet-filter-is-enabled)
  * [Enable/Disable Key Repeat](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/MacOS-Administration#enabledisable-key-repeat)
  * [Mount NFS Shares on Boot](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/MacOS-Administration#mount-nfs-shares-on-boot)
  * [Set DNS with scutil](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/MacOS-Administration#set-dns-with-scutil)
  * [User Creation](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/MacOS-Administration#user-creation)
* [Launchd](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/MacOS-Administration#launchd)
* [Troubleshooting](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/MacOS-Administration#troubleshooting)

# Commands

* __codesign__: manage application signatures.
  * Examples
  * `codesign -dv --verbose=4 /Path/To/Application.app`: dumps signed application information.
* __defaults__: interacts with certain system defaults.
  * Examples
  * `defaults read /var/db/dslocal/nodes/Default/users/[username].plist generateduid`: reads the `generateduid` value for a user.
  * `defaults -currentHost write com.apple.screensaver idleTime 0`:  disables the screensaver.
  * `defaults write com.apple.desktopservices DSDontWriteNetworkStores true`: disables creation of `.DS_Store` files.
* __dscacheutil__: gather information, statistics and initiate queries to the Directory Service cache.
  * Examples
  * `dscacheutil -q group | grep gid`:  list all in-use GIDs in the system.
  * `dscacheutil -flushcache`:  flush the DNS cache.
* __dseditgroup__: modifies group membership.
  * Examples
  * `dseditgroup -o edit -a someUserName -t user admin`: adds *someUserName* to the *admin* group.
* __hdiutil__:  controls mounting and unmounting of Disk Mountable Group (DMG) files.
  * Examples
  * `hdiutil info`: gather information about what DMGs are mounted and where.
  * `hdiutil attach /path/to/diskimage.dmg`: mount the DMG file.
  * `hdiutil convert /path/to/example.dmg -format UDTO -o /path/to/example.cdr`: convert a DMG to an ISO (the _cdr_ extension can be safely renamed to _iso_).
  * `hdiutil detach /dev/mountedVirtualDisk`: dismount the DMG file.
* __installer__:  system software and package installer.
  * Examples
  * `installer -pkg /path/to/package.pkg -target /`:  installs package into the default root system storage device.
* __ipconfig__: control of IP configuration.
  * Examples
  * `ipconfig set [device] DHCP`: sets an IP configuration to DHCP or renews the lease.
* __launchctl__: control LaunchD
  * Examples
  * `launchctl load -w /System/Library/LaunchDaemons/someservice.plist`: enable/load the someservice service.
* __lsof__: list ports
  * Examples
  * `lsof -i -n -P | grep LISTEN`:  display all currently open and listening ports.  This is the MacOS equivalent of `netstat -tulpn |grep LISTEN`.
* __networksetup__:  control all aspects of network configuration
  * Examples
  * `networksetup -listnetworkserviceorder`:  display list of network services in connection order preference.
  * `networksetup -setv6off [adapter]`:  turn off IPv6 support on a given adapter.
  * `networksetup -setmanual [network service] [IP] [subnet] [router]`:  set the TCP/IP configuration for `[network service]` statically.
* __osascript__: execute AppleScripts and other OSA language scripts.
* __pfctl__: packet filter control
  * Examples
  * `pfctl -s info`:  information about the state of the firewall, including whether it is enabled or disabled.
  * `pfctl -e`: enable packet filter.
  * `pfctl -sr`: show firewall rules.
* __plutil__: tool for handling .plist files.
  * Examples
  * `plutil -convert xml1 /path/to/file.plist`:  convert a binary .plist file to an XML version in-place.
  * `plutil -convert binary1 /path/to/file.plist`:  convert a XML .plist file back into a binary version in-place.
* __scutil__:  manage system configuration parameters
  * Examples
  * `scutil --dns`:  dump all DNS resolver information.
  * `scutil –-set HostName [new hostname]`:  sets the hostname of the machine, visible from the terminal and over network services like SSH.
  * `scutil –-set ComputerName [new computername]`:  sets the "friendly" name of the machine, visible on the Mac itself.
  * `scutil –-set LocalHostName [new localhostname]`:  sets the local name of the machine for certain protocols, most notably Bonjour and Airdrop.
* __security__:  command line interface to the keychains and Security framework
  * Examples
  * *security list-keychains*:   displays or manipulates the keychain search list.
* __softwareupdate__:  checks for new and updated versions of installed software.
  * Examples
  * `softwareupdate --schedule off`:  turns off all automatic software updates.
  * `softwareupdate --list`:  lists all available software updates.
  * `softwareupdate -ia`:  install all software updates.
* __spctl__: manage the security assessment policy subsystem.
  * Examples
  * `spctl -a -v --type install [package filename]`: verify signature of a package.
* __systemsetup__: configuration tool for some machine settings available in System Preferences.
  * Examples
  * `systemsetup -getremotelogin`: check status of SSH login.
  * `systemsetup -setremotelogin on`: enable SSH login.
  * `systemsetup -setremotelogin off`: disable SSH login.
  * `systemsetup -f -setremotelogin off`: disable SSH login without prompting.
* __tcpdump__:  dumps network packets.
  * Examples
  * `tcpdump -pni [adapter] host [target IP]`:  dumps all network packets over [adapter] associated with [target IP].

# Procedures

## Add/Remove Login Items from a User

Login Items are commands and applications that execute when a user is logged into a desktop. The `plist` target that contains these is located in `~/Library/Application Support/com.apple.backgroundtaskmanagementagent/backgrounditems.btm`.

* __Add a Login Item__:

> osascript -e 'tell application "System Events" to make login item at end with properties {path:"/path/to/itemname", hidden:false}'

* __Add an Application as a Login Item__:

> osascript -e 'tell application "System Events" to make login item at end with properties {path:"/Applications/EventScripts.app", hidden:false}'

* __Get Names of All Login Items__:

> osascript -e 'tell application "System Events" to get the name of every login item'

* __Delete a Login Item__:

> osascript -e 'tell application "System Events" to delete login item "name"'

## Change a Hostname

Changing a hostname on MacOS is not quite as easy as it is in other OSes but still is not too bad.  It needs to be changed in three locations via the `scutil` tool, then flush the DNS cache and possibly restart the machine.

```
sudo scutil --set ComputerName "newname"
sudo scutil --set LocalHostName "newname"
sudo scutil --set HostName "newname"
sudo dscacheutil -flushcache
```

## Check if Packet Filter is Enabled

Sometimes you need a quick check, such as in a system service, as to whether or not the Packet Filter firewall is currently enabled.  Since the `pfctl` command itself does not provide a way to do this, we much chain one together.

```
pfctl -s info 2>/dev/null | grep Status | [ \$(awk '{print \$2}') == Enabled ]
```

## Enable/Disable Key Repeat

Starting in El Capitan key repeat is sometimes broken.  To re-enable enter into a terminal the following and relaunch applications:

> defaults write NSGlobalDomain ApplePressAndHoldEnabled -bool false

If for some reason you do not wish to have this feature any longer, enter the following into a terminal and restart applications:

> defaults write NSGlobalDomain ApplePressAndHoldEnabled -bool true

## Mount NFS Shares on Boot
Create *_BOTH_* of the following entries for a write-capable NFSv3 mount that automatically mounts at boot.

_/etc/fstab_:

```
[NFS Server IP]:[export] [local target dir] nfs rw,bg,hard,resvport,intr,noac,nfc,tcp,nolocks,locallocks,nosuid 0 0
```

_/etc/auto_nfs_

```
[local target dir] -fstype=nfs,rw,bg,hard,resvport,intr,noac,nfc,tcp,nolocks,locallocks,nosuid nfs://[NFS Server IP]:[export]
```

## Set DNS with `scutil`
Normally when setting DNS you'll want to use `networksetup` but in certain circumstances that command will not be available, such as when doing a fresh installation. To set via the always available `scutil` follow the following procedure. This will NOT persistent across reboots (`ncutil` is used for that purpose).

* Open a Terminal
* Enter the following commands. Pay attention to the _key_ value from the `list` command as it will have to be used with the `set` command.

```
scutil
> list
 [...]
 subkey [6] = [state]:/Network/Service/[key]
 subkey [7] = [state]:/Network/Service/[key]/IPv4
 subkey [8] = [state]:/Network/Service/[key]/IPv6
 [...]
> open
> d.init
> d.add ServerAddresses * [desired DNS server] [another desired DNS server]
> set [state]:/Network/Service/[key]/DNS
> quit
```

## User Creation
Pulled from [http://www.maclife.com/article/columns/terminal_101_creating_new_users](http://www.maclife.com/article/columns/terminal_101_creating_new_users), the process of creating a user on MacOS is unfortunately more complicated than on Linux.  The following commands will get it done:
```
dscl . create /Users/[user]
dscl . create /Users/[user] RealName "[User Name]"
scl . passwd /Users/[user] [PASSWORD] (Optional)
dscl . create /Users/[user] UniqueID [unique user ID]
dscl . create /Users/[user] PrimaryGroupID [unique group ID]
dscl . create /Users/[user] UserShell /bin/bash
dscl . create /Users/[user] NFSHomeDirectory /Users/[user]
dscl . append /Groups/admin GroupMembership [user] (Optional}
chown -R [user]:staff /Users/[user]
```

# Launchd
*Launchd* is the init system used by MacOS. It has no concept of dependency and requires the use of *plist* files to define behavior. *Launchd* services are broken down into two components, *daemons* and *agents*.
* __daemons:__ able to run without a user logged in. Cannot display information using the GUI.
  * __Location(s):__
  * `/System/Library/LaunchDaemons` (Apple)
  * `/Library/LaunchDaemons` (non-Apple)
* __agents:__ run after a user has logged in. The __user-specific__ LaunchAgents are launched in the user's context and therefore can display information through the window server/GUI, but others cannot.
  * __Location(s):__
  * `/System/Library/LaunchAgents` (Apple)
  * `/Library/LaunchAgents` (non-Apple)
  * `~/Library/LaunchAgents` (user)

# Troubleshooting
**Problem:** when setting a hostname you receive an error, `SCPreferencesSetLocalHostName() Invalid argument`.

**Solution:** change a few of the special characters if any are used (OSX does not allow the use of underscores (_) in hostnames).
