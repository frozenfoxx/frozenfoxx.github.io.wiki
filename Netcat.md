# Table of Contents
* [Options](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Netcat#options)
* [Operations](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Netcat#operations)
* [Procedures](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Netcat#procedures)

[Netcat](http://nc110.sourceforge.net/) is a powerful networking tool available on most Linux and Unix distributions.  It allows you to arbitrarily create network pipes and can be easily scripted which lends tremendous power to an enterprising user.

# Options
* __-e:__  allows execution of a program upon connect.  __Note:__  requires compilation with `-DGAPING_SECURITY_HOLE`.
* __-l:__ set Netcat into *listen* mode.
* __-k:__ forces netcat to continue listening after its current connection is completed.
* __-n:__ do not do any DNS/service lookups for addresses, hostnames, or ports.
* __-v:__ verbose output.
* __-p:__ specify the source port.

# Operations
* `nc [IP] [PORT]`:  connect to a socket *IP:port*.
* `nc -nlkv [PORT]`:  set up a listen server on a given port.
* `nc -nlkv [PORT] -e /bin/sh`:  set up a listen server on a given port that executes `/bin/sh` upon a connection
* `nc -l -p [PORT] > out.file`:  dump whatever is received to a file named *out.file*.
* `nc -w 3 [IP] [PORT] < out.file`:  send the contents of a file, *out.file*, to a socket.

# Procedures

## Transfer a File
* On the receiving host, run:

```
nc -nl [PORT] > received.file
```

* On the sending host, run:

```
nc -w 3 [IP] [PORT] < sending.file
```
