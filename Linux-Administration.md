# Table of Contents
* [Commands](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#commands)
* [Firewall](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#firewall)
* [Procedures](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#procedures)
  * [Add a Service to SystemD](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#add-a-service-to-systemd)
  * [Add an SSL Certificate to be Trusted](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#add-an-ssl-certificate-to-be-trusted)
  * [Apt Repository Management](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#apt-repository-management)
  * [Automount NFS Shares](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#automount-nfs-shares)
  * [Configure OpenSSH to Use a Key for a Host or Domain](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#configure-openssh-to-use-a-key-for-a-host-or-domain)
  * [Creating Large >2TB Partitions](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#creating-large--2tb-partitions)
  * [Generate Password Hashes](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#generate-password-hashes)
  * [Remove Services From SystemD](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#remove-services-from-systemd)
  * [Upgrade Ubuntu](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#upgrade-ubuntu)
* [Recipes](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#recipes)
* [Status](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#status)
  * [Top Memory Consumers](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#top-memory-consumers)
  * [Raw Copy Status Update](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#raw-copy-status-update)
* [Troubleshooting](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#troubleshooting)
  * [Bind](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#bind)
  * [Python](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#python)
  * [RPM](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#rpm)
  * [Ruby](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Linux-Administration#ruby)

# Commands
* __avahi-browse:__ browse for mDNS/DNS-SD services using the Avahi daemon.
  * `-a`: browse for all services on the LAN.
  * `-r`: resolve services found automatically.
  * `-t`: terminate after dumping a list.
  * __Examples:__
  * `avahi-browse -art`:  pull and resolve all mDNS/DNS-SD devices on the local network and terminate.
* __dmidecode:__  reads the system DMI table to display hardware and BIOS information.
* __ecryptfs-unwrap-passphrase:__  displays the encryption key for a user's home directory.
* __genisoimage:__ make ISO files, based on `cdrkit`.
  * `-l`: allow full 31 character filenames.
  * `-J`: generate Joliet directory records in addition to regular iso9660 file names.
  * `-R`: generate System Use Sharing Protocol (SUSP) and Rock Ridge (RR) records using the Rock Ridge protocol.
  * __Examples:__
  * `genisoimage -lJR -o [output name].iso [source directory path]`: create an ISO with Rock Ridge and Joilet extensions with full character filenames from [source directory path] as [output name].iso.
* __journalctl:__  SystemD interface for viewing and interacting with logs.
  * `-f`:  "follow" logs as they are created, analogous to `tail -f`.
  * `-u [service]`:  view logs for a given service only
  * __Examples:__
  * `journalctl -u bind9.service -f`:  follow logs for the bind9 service as they are created.
* __logrotate -vf [path to config]:__  manually runs logrotate on a configuration.
* __lsmod__: list kernel modules in use.
* __lsof__:  list open _files_.
  * Examples
  * `lsof -i -n -P | grep LISTEN`: display all currently open and listening ports.
  * `lsof -i :[port]`: show process using a port.
* __mkisofs:__ make ISO files, based on `cdrtools`.
  * `-l`: allow full 31 character filenames.
  * `-J`: generate Joliet directory records in addition to regular iso9660 file names.
  * `-R`: generate System Use Sharing Protocol (SUSP) and Rock Ridge (RR) records using the Rock Ridge protocol.
  * __Examples:__
  * `mkisofs -lJR -o [output name].iso [source directory path]`: create an ISO with Rock Ridge and Joilet extensions with full character filenames from [source directory path] as [output name].iso.
* __modinfo:__ list the capabilities for a kernel module
  * __Examples:__
  * `modinfo i915`: list the capabilities and `options` for the Intel i915 graphics driver.
* __pacman:__ manage packages using Pacman (Arch Linux).
  * __Examples:__
  * `pacman -Syu`: update and upgrade system packages.
  * `pacman -S [package]`: install a package.
* __rsync:__ copies files from one place to another.
  * __Examples:__
  * `rsync --bwlimit=[speed in kb/second] [source] [dest]`: rate limits a transfer to the speed listed.
* __showmount:__ display all exported file systems from an NFS server.
  * __Examples:__
  * `showmount -e [IP|hostname]`: display mounts exported from a host.
* __ssh-keygen:__ generate keys for OpenSSH.
  * __`-t`:__ specify key type
  * __`-b`:__ specify bit strength
  * __Examples:__
  * `ssh-keygen -t ecdsa -b 521`: generate a 521-bit key using the ECDSA algorithm.
  * `ssh-keygen -t rsa -b 4096`: generate a 4096-bit key using the RSA algorithm.
* __systemctl:__ SystemD interface for managing services.
  * __`no arguments`:__ list all services.
  * __`-u`:__ specify an individual unit ("service").
* __systool:__ show currently-loaded options.
  * __Examples:__
  * `systool -m i915 -av`: show all currently loaded options for the i915 module.
* __tcpdump:__ network traffic dumper.
  * __`-A`:__ print packets in ASCII.
  * __`-i [interface]`:__ limit capture to a given interface (or `any` for all).
  * __`-n`:__ don't convert addresses to names.
  * __`-n dst host [IP]`:__ filter for packets only toward a destination host IP.
  * __`-p`:__ do __NOT__ put the interface into promiscuous mode.
* __update-ca-certificates:__ update /etc/ssl/certs and certificates.crt.  Reads `/usr/share/ca-certificates` and `/usr/local/share/ca-certificates` to generate the list.
* __wget:__ downloads files from URIs.
  * __`--content-disposition`:__ uses Content-Disposition headers which let a server dictate the resultant filename.
  * __`--read-timeout=X`:__ sets a number of `X` seconds for read data before considering an attempt failed.
  * __`--retry-connrefused`:__ considers connection refused a transient error and tries again.
  * __`-t X`:__ sets a maximum number of `X` retries.
  * __`--timeout=X`:__ sets a number of `X` seconds of no data before considering an attempt failed. Sets several types.
  * __`--waitretry=X`:__ sets `X` seconds for retries.

# Firewall
Linux firewall is typically maintained by iptables.

* __Allow a port in:__ `iptables -A INPUT -p [tcp/udp] --dport [port] -j ACCEPT`
* __Allow a port range in:__ `iptables -A INPUT -p [tcp/udp] --match multiport --dports [start]:[end] -j ACCEPT`
* __Allow ICMP (ping) in:__ `iptables -A INPUT -p icmp -j ACCEPT`
* __Delete chain:__ `iptables -X`
* __Flush rules:__  `iptables -F`

# Procedures

## Add a Service to SystemD
Create a `servicename.service` file and place it in `/etc/systemd/user/`. You can technically put the service file anywhere but this will differentiate it from files maintained by packages.

```
ln -s /etc/systemd/user/[servicename].service /etc/systemd/system/
systemctl daemon-reload
```

## Add an SSL Certificate to be Trusted
*Ubuntu*

```
$ sudo cp [certificate to be trusted] /usr/local/share/ca-certificates/
$ sudo update-ca-certificates
```

## Apt Repository Management
* __add repository key:__  `wget -qO - http://deb.project.net/keyname.key | sudo apt-key add -`
* __list repository keys:__ `apt-key list`

## Automount NFS Shares
*Raspbian*

**/etc/fstab**

```
[server]:[path to export] [local mountpoint] nfs defaults,x-systemd.automount 0 0
```

## Configure OpenSSH to Use a Key for a Host or Domain

* Create a suitable key, note the storage location

```
ssh-keygen -t ecdsa -b 521
```

* Add the key and domain/host to the user's `~/.ssh/config`.

__~/.ssh/config__
```
Host [name, e.g. github]
  HostName [domain or hostname, e.g. github.com]
  User git
  IdentityFile ~/.ssh/[secret key file name]
```

## Creating Large (> 2TB) Partitions

```
fdisk -l /dev/disk/by-uuid
parted /dev/disk-to-modify
mklabel gpt
unit TB
mkpart primary 0 <target TB>
print
quit
mkfs.ext4 /dev/disk-just-made
```

## Generate Password Hashes
Sometimes you need to be able to generate a password hash for the `/etc/shadow` file manually.  You can easily do this with Python.

__md5:__

```
python -c "import random,string,crypt; randomsalt = ''.join(random.sample(string.ascii_letters,8)); print crypt.crypt('[PASSWORD STRING HERE]', '\$1\$%s\$' % randomsalt)"
```

__sha256:__

```
python -c "import random,string,crypt; randomsalt = ''.join(random.sample(string.ascii_letters,8)); print crypt.crypt('[PASSWORD STRING HERE]', '\$5\$%s\$' % randomsalt)"
```

__sha512:__
```
python -c "import random,string,crypt; randomsalt = ''.join(random.sample(string.ascii_letters,8)); print crypt.crypt('[PASSWORD STRING HERE]', '\$6\$%s\$' % randomsalt)"
```

## Remove Services From SystemD

```
systemctl stop [servicename]
systemctl disable [servicename]
rm /etc/systemd/system/[servicename]
rm /etc/systemd/system/[servicename] symlinks that might be related
systemctl daemon-reload
systemctl reset-failed
```

## Upgrade Ubuntu

```
sudo apt-get install update-manager-core`
do-release-upgrade
```

# Recipes
* __Examine traffic to a port on an interface:__ `tcpdump -pni [interface] port [port] -A`
* __Find old files:__ `find [directory] -mtime +[days]`
* __Spy on process output:__ `strace -e trace=write -s1000 -fp [pid] 2>&1 | grep -o '".\+[^"]"'`

# Status

## Top Memory Consumers
* __Issue:__ frequently you need to know the top memory-consuming processes on a system at a point in time, typically for scripting.
* __Solution 1:__ dump processes and sort off the memory resident field, then reverse to show in descending order.

```
$ ps aux | sort -nk +4 | tail | sort -rnk +4
```

* __Solution 2:__ dump processes and sort off the memory resident field, then reverse to show in descending order for the top twenty processes.

```
$ ps aux | sort -nk +4 | tail -20 | sort -rnk +4
```

## Raw Copy Status Update
* __Issue:__  sometimes when doing a raw copy with `dd` it appears that the process has either taken too long or hung.  Before completely killing it (since there is no resume) it would be helpful to obtain some status information.
* __Solution 1:__  sending a *SIGUSR1* signal to the `dd` process will get a status update.

```
 $ ps -ef | grep dd | awk '{print $2}' | xargs kill --signal SIGUSR1
 $ kill -SIGUSR1 `pidof dd`
```

# Troubleshooting

## Bind
* __Issue:__  receiving errors in the log about `insecurity proof failed` or `no valid RRSIG resolving`.
* __Solution:__  one of the DNS resolvers in the `/etc/bind/named.conf.options` is not set up to handle DNSSEC but BIND is trying to use DNSSEC.  Either disable DNSSEC or remove the offending resolver.

* __Issue:__  DNS queries are not resolving though the service is running.
* __Solution:__
  * bind may be trying to use an IPv6 address to do lookups but no IPv6 is supported on your network.  Adjust the default options for bind to use only IPv4 for lookups.
  * `/etc/default/bind9`: (Ubuntu/Debian)

```
# run resolvconf?
RESOLVCONF=no

# startup options for the server
OPTIONS="-u bind -4"
```

## Python
* __Issue:__ `pip` or `pip3` fails to install a package, citing an error message like:

```
[...]
File "/usr/lib/python3.5/encodings/ascii.py", line 26, in decode
        return codecs.ascii_decode(input, self.errors)[0]
    UnicodeDecodeError: 'ascii' codec can't decode byte 0xc3 in position 139: ordinal not in range(128)
[...]
```

* __Solution:__ this has to do with an unset system locale encoding.  Depending on your needs your solution will vary.

If you only need the settings for the current session, simply change the `LC_ALL` variable to the default system locale.  Assuming your locale has been set to `en_US.UTF-8` you can set it as such:

```
$ export LC_ALL="en_US.UTF-8"
```

To persist those changes, you'll want to modify your system settings in addition to the above.

*Ubuntu*:  `/etc/default/locale`

In some systems you may not have the desired locale built.  On those systems (such as Docker images) you'll need to generate and then set the locale:

*Ubuntu*

```
$ sudo apt-get update && sudo apt-get install -y locales
$ sudo locale-gen [desired locale, i.e. en_US]
$ export LC_ALL="[locale]"
$ sudo vim /etc/default/locale
```

## RPM
* __Issue:__  RPM database complains that a package is specified by multiple installed packages.
* __Solution 1:__  use `package-cleanup`, a part of `yum-utils`

```
package-cleanup --cleandupes
```

* __Solution 2:__  look for all duplicate packages specified with different architectures and pass to a `rpm -e` command.

```
rpm -q --queryformat "%{name}.%{arch}\n" [packages] | grep [undesirable architecture] | xargs rpm -e
```

## Ruby

* __Issue:__ when trying to `gem install [some gem]` you get a failure due to a failure to build native extensions.  This will usually present as:

```
Execution of 'gem install [options] [name]' returned 1: Building native extensions.  This could take a while...
ERROR:  Error installing [name]:
        ERROR: Failed to build gem native extension.
```

* __Solution:__ this problem means some system dependency for the gem is missing.  Most commonly the generic build environment libraries for your distro are missing and can be rectified with either:

*Debian/Ubuntu*:

```
apt-get install build-essential
```

*RedHat/CentOS*:

```
yum install build-devel
```

If that does not solve the problem you'll need to find what system packages are missing and install them.
