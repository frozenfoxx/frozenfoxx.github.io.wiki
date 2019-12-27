# Table of Contents

* [Commands](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Windows-Administration#commands)
* [Procedures](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Windows-Administration#procedures)

# Commands
* __mklink [source] [target]:__  creates a symbolic link.
  * __/d:__  creates a directory symbolic link. By default, mklink creates a file symbolic link.
  * __/h:__  creates a hard link instead of a symbolic link.
  * __/j:__  creates a Directory Junction.
  * __/?:__  displays help at the command prompt.

* __net user [username] [password]:__  user control.
  * __/ADD:__  adds the user.
  * __/DOMAIN:__ apply modifications to the domain as well.
  * __/PASSWORDCHG:Yes:__  allow user to change his/her password.

* __powercfg__: power configuration in Windows.
  * __-lastwake:__ show the process that last awoke the system.
  * __Examples__
    * `powercfg -lastwake`: shows the last process that woke the system.

* __sfc__:  system file check.
  * __/scannow:__  initiates the scan immediately

# Procedures

## Cygwin

* __Multiple users:__ after Cygwin is installed it will NOT automatically update `/etc/passwd` and `/etc/group` to reflect new users added into a system. From within the Cygwin environment run the following commands to update:

```
mkpasswd -l > /etc/passwd
mkgroup -l > /etc/group
```

* __Update CA SSL Certificates:__ sometimes the SSL certificate database is out of date in Cygwin. To fix this run `update-ca-trust`.
