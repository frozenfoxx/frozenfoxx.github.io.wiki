There are literally thousands of ways to get a system to perform any number of creative solutions to difficult problems.  This page is dedicated to some of the more useful ones I've found.

# Table of Contents
* [Shell Scripting](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#shell-scripting)
* [Editing](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#editing)
  * [Case Insensitive Searching](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#case-insensitive-searching)
  * [Replace Last Line in a Remote File](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#replace-last-line-in-a-remote-file)
* [File Operations](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#file-operations)
  * [Backup or Restore Disk with a Compressed ISO](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#backup-or-restore-disk-with-a-compressed-iso)
  * [Change Permissions on a Directory Including Dotted Files](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#change-permissions-on-directory-including-dotted-files)
  * [Change Permissions on Directories and Not Files](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#change-permissions-on-directories-and-not-files)
  * [Change Permissions on Files and Not Directories](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#change-permissions-on-files-and-not-directories)
  * [Create Directories from Filenames](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#create-directories-from-filenames)
  * [Convert data and ASCII](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#convert-data-and-ascii)
  * [Convert FLAC to MP3](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#convert-flac-to-mp3)
  * [Show Real Sizes of Directories from the Top Level](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#show-real-sizes-of-directories-from-the-top-level)
* [Networking](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#networking)
  * [cURL Post to Jenkins](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#curl-post-to-jenkins)
  * [Dump JSON Response via cURL/Ruby](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#dump-json-response-via-curlruby)
  * [Fast and Simple HTTP Servers](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#fast-and-simple-http-servers)
  * [SSH Bastion Hosts](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#ssh-bastion-hosts)
  * [SSH KeepAlives](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#ssh-keepalives)
  * [Use SSH as a Proxy Server](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#use-ssh-as-a-proxy-server)
* [Python](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#python)
  * [Upgrade All PIP Packages](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#upgrade-all-pip-packages)
* [Rake](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#rake)
  * [List All Rake Targets](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#list-all-rake-targets)
* [RPM](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#rpm)
  * [Build a Custom RPM](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#build-a-custom-rpm)
  * [List Contents of an RPM](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#list-contents-of-an-rpm)
* [Ruby](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#ruby)
  * [Upgrade and Cleanup All Gems](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Shell-Tricks#upgrade-and-cleanup-all-gems)

# Shell Scripting

* __Generate Linux-compatible, SHA-512 password (Python):__

```
$ python3 -c "from getpass import getpass; from crypt import *; \
    p=getpass(); print('\n'+crypt(p, METHOD_SHA512)) \
    if p==getpass('Please repeat: ') else print('\nFailed repeating.')"
```

* __Generate password and replace in a file:__
  * export PASSWORD=`openssl rand -base64 15`; echo "Your password is $PASSWORD"; sed -i.bak s#CHANGE_ME#$PASSWORD# [path/to/file]

* __Generate tokens / randomized strings:__
  * `openssl rand -base64 32`
  * `tr -cd '[:alnum:]' < /dev/urandom | fold -w30 | head -n1`
  * `python -c 'import base64; import os; print(base64.encodestring(os.urandom(32)))'`

* __Replace characters in a file:__
  * `cat [input_file] | tr '\n' ',' > [output_file]`
  * __Note:__  this example uses `tr`, the *translate* command, to change all end of lines to commas.

* __Reverse an IP address for DNS:__
  * This is most useful when building `bind` configurations.
  * `echo '192.168.1.1' | { IFS=. read w x y z; echo "$z.$y.$x.$w.in-addr.arpa."; }`
  * `echo '192.168.1.1' | awk 'BEGIN{FS="."}{print $4"."$3"."$2"."$1}'`
  * `echo '192.168.1.1' | awk 'BEGIN{FS="."}{print $4"."$3"."$2"."$1".in-addr.arpa"}'`

* __Retrieve fields from the end of a string with awk:__
  * This is for some positive integer value of *X*.  i.e. two fields from the end, ''awk '{print $(NF-2)}'.
  * `awk 'print $(NF[-x])}'`

* __Rename files in batch:__
  * This will use regular expressions (regex) to rename.
  * `find -name "*some file names with spaces*" -type f | rename 's/ /_/g'`

* __Strip extensions with *basename*:__
  * This would result in "*filename*" with the suffix *.extension* removed.
  * `basename filename.extension .extension`

* __Yank multiple lines with `sed`:__
  * This version assumes a block of text from the start line number to the finish line number.

```
cat input_file | sed -e '[start line],[end line]'!d > output_file.out
sed -e 'l1,l2!d' input_file > output_file.out
```

* __Remove empty lines with `grep`:__
  * `grep -v ^$`

# Editing

## Case Insensitive Searching

* *VIM*:

```
 :set smartcase
 \c in the search string (*i.e.* /SomeString\c)
```

* *LESS*:

```
*-i* command prior to search
```

## Remove Blank Lines

* *VIM*:

```
:g/^$/d
```

## Replace Last Line in a Remote File

Judicious use of `sed` will allow you to strip the last line which you can then replace via `echo` without too much trouble.  The following example will show you how to do this to a remote `/etc/fstab` on OS X.

```
ssh -o StrictHostKeyChecking=no -t -i ~/.ssh/[trusted private key] [remote user with sudo]@[target IP] "sudo sed -i '' -e '$ d' /etc/fstab ; sudo bash -c 'echo \"1.2.3.4:/vol/export_vol   /mnt/      nfs     rw,bg,hard,intr,noac,tcp   0       0\" >> /etc/fstab'"
```

# File Operations

## Backup or Restore Disk with a Compressed ISO

*Backup*

```
fdisk -l
sudo dd bs=4M if=/dev/[disk from fdisk to backup] | gzip > /path/to/image-`date +%d%m%y`.gz
```

*Restore*

```
fdisk -l
gzip -dc /path/to/image.gz | sudo dd bs=4M of=/dev/[disk from fdisk to restore]
```

## Change Permissions on Directory Including Dotted Files

```
 find [location to search] [command] [arguments] {} +
```

* __Notes:__  Normally doing a `chown` or `chmod` on all files via * will ignore files and directories starting with a dot (.).  This is a fast way to perform either of these functions on an entire directory though it can be applied to other similar functions as well.
* __Example:__ `find . -exec chown foxx:church {}  +`

## Change Permissions on Directories and Not Files

```
find [path] -type d -exec chmod [permissions] '{}'\;
```

* __Notes:__  sometimes it's useful to change the permissions on directories recursively without wishing to change the files.
* __Example:__  `find /export/home/ -type d -exec chmod 775 '{}' \;``

## Change Permissions on Files and Not Directories

```
 find <path> -type f -exec chmod [permissions] '{}'\;
```

* __Notes:__  sometimes it's useful to change the permissions on files through a collection of directories without wishing to change the directories.
* __Example:__  `find /export/home/ -type f -exec chmod -x '{}' \;`

## Convert data and ASCII

* Convert from data to ASCII: `dd conv=ascii if=[data file] of=[ascii file]`
* Convert from ASCII to data: `dd conv=ebcdic if=[ascii file] of=[data file]`

## Convert FLAC to MP3

```
#!/bin/bash

for a in ./*.flac; do
  ffmpeg -i "$a" -qscale:a 0 "${a/%flac/mp3}"
done
```

* __Notes:__ requires `ffmpeg`, `flac`, and `lame`.

## Create Directories from Filenames

```
cd [target directory] &&
for i in ./*.[extension]; do
    d=$(basename "$i" .[extension])
    mkdir "$d" && mv "$i" "$d"
 done
```

## Show *Real* Sizes of Directories From the Top Level

```
du -xh | sed -e [expression] -e [expression] | cut [columns] | sort -u | sed [expression]
```

* __Notes:__  frequently you'll have a nest of directories with multiple files and wish to know the size of not just the entire tree but of each subdirectory as if it were a single file.  This also skips NFS mounts and other multi-filesystem mounts for performance reasons.
* __Example:__  `du -xh | sed -e 's/  */ /g' -e 's/*/ /g' -e 's/ /\//g' | cut -f2,4 -d \/ | sort -u | sed 's/\//		/g'`

# Networking

## cURL POST to Jenkins

* __Issue:__  it's highly desirable to launch "builds" from Jenkins via remote trigger, such as when a prerequisite build is completed on another system.
* __Solution 1:__  in the Jenkins build configuration you can set it to be signaled by a REST call using a set token.  Calling this via a cURL call isn't hard at all, but requires a user/password combination.

```
curl -X POST http://jenkins-host.somecompany.net:8080/job/Job%20Name%20Here/build -d token=TOKEN_FROM_JOB_CONFIG --user 'USERNAME:PASSWORD'
```

* __Notes:__  if you do NOT use a properly-authenticated user Jenkins will return a 404, path not found error.  The job path is most likely there, it's just the user's not able to "log in" and see it.

## Dump JSON Response via cURL/Ruby

* __Issue:__  normally JSON responses can be ugly and sometimes you just want to quickly see the values without tearing a program apart.
* __Solution 1:__  via Ruby and cURL you can quickly dump a clean, legible version of the JSON response.

```
curl -s "http://somewhere.net/json" | ruby -rjson -e 'print JSON.pretty_generate(JSON.parse(STDIN.read))'
```

## Fast and Simple HTTP Servers

* __Issue:__ there are all sorts of instances where simply hosting a file for quick retrieval is necessary without the overhead of installing and configuring a full-blown web server like Apache or NGINX.  Fortunately there are numerous ways to quickly stand up a HTTP server for file serving.
* __Solution 1:__ via Ruby:

```
ruby -run -e httpd . -p 9090
```

* __Solution 2:__ via Python:

```
python -m SimpleHTTPServer 9090
```

## SSH Bastion Hosts

* __Issue:__ do not have direct SSH access to a system, but to a secondary system that DOES have access.
* __Solution:__ SSH use what's called a "bastion host" to proxy commands. This is done via the `ProxyCommand` directive. For example, put this into your `~/.ssh/config` to proxy all SSH commands through a host `bastion` to reach the target `private1`:

__~/.ssh/config__
```
Host private1
  IdentityFile ~/.ssh/rsa_private_key
  ProxyCommand ssh user@bastion -W %h:%p

Host bastion
  IdentityFile ~/.ssh/bastion_rsa_key
```

## SSH KeepAlives

* __Issue:__  ssh sessions can get dropped without constant activity within an activity threshold set on a server.
* __Solution 1:__ adjust the ''ServerAliveInterval'' value on the client.

*/etc/ssh/ssh_config*

```
 [...]
 ServerAliveInterval 20
 [...]
```

## Use SSH as a Proxy Server

```
ssh -L [bind address:][bind port]:[remote host]:[remote port] [user]@[remote server]
```

* __Notes:__  It can be quite useful to have a proxy server set up for restrictive network port settings.  OpenSSH can be configured to do this on the fly multiple ways.  It will create an SSH tunnel to the remote server as usual but bind a requests made on a particular port to be forwarded to be made on the remote host through the tunnel.  If “[bind address]:” is omitted it is assumed to be localhost.
* __Example:__  `ssh -L 8080:172.31.255.31:81 someuser@172.31.255.31`

```
ssh -D [bind address:][bind port] [user]@[remote server]
```

* __Notes:__  It is also possible to configure OpenSSH to dynamically as a SOCKS 4/5 proxy.  This allows much more freedom of tunnel usage since it allows the remote server to forward requests.  If [bind address:] is omitted it is assumed to be *localhost*.
* __Example:__  `ssh -D 5218 someuser@172.31.255.31`

# Python

## Upgrade All PIP Packages
* __Issue:__  `pip` does not currently have an easy method to upgrade all packages.
* __Solution:__  run the following command:

```
pip freeze --local | grep -v '^\-e' | cut -d = -f 1  | xargs pip install -U
```

# Rake

## List All Rake Targets
* __Issue:__ unlike make, knowing what targets are available in a Ruby project using rake is anything but obvious.  The user needs to know what targets are available.
* __Solution:__  Use the `-T` option on rake.

```
$ rake -T
```

# RPM

## Build a Custom RPM
* __Issue:__ need a custom RPM built, given source and a SPEC file.
* __Solution 1:__ first build the RPM directory structure

```
mkdir -p ~/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}
```

* Place the source tarball in the `SOURCES` directory, and the SPEC file in the `SPECS` directory.
* Edit the `SPEC` file to customize to one's liking.
* Change into the `rpmbuild` directory and issue the binary build command:

```
rpmbuild -bb --define '_topdir '`pwd` SPECS/[spec file].spec
```

* The resultant binary RPM will be located in the `RPMS` directory, ready for installation.

## List Contents of an RPM
* __Issue:__  don't want to install an RPM without knowing exactly what files are contained and where it's going to put them.
* __Solution 1:__ use the query, list, and package options.

```
rpm -qlp [package].rpm
```

# Ruby

## Upgrade and Cleanup All Gems
* __Issue:__  `gem` does not currently have an easy method to upgrade **AND** clean up old versions of gems.
* __Solution:__  run the following commands:

```
gem update `gem list | cut -d ' ' -f 1`
gem cleanup `gem list | cut -d ' ' -f 1`
```
