# Table of Contents
* [Options](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Ncat#options)
* [Procedures](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Ncat#procedures)

[Ncat](https://nmap.org/ncat/) is a full-featured arbitrary network tool designed to replace the popular Netcat.

# Options
* __-e/--exec:__  execute a command.
* __-l:__  set ncat into listen mode at a given port.

# Procedures
* Connect to example.org on TCP port 8080.

```
ncat example.org 8080
```

* Listen for TCP connections on port 50000.

```
ncat -l 50000
```

* Redirect TCP port 8080 on the local machine to host on port 80.

```
ncat --sh-exec "ncat example.org 80" -l 8080 --keep-open
```

* Bind to TCP port 50001, allow multiple connections, and attach `/bin/sh` to every one.

```
ncat -e "/bin/sh" -l 50001 --keep-open
```

* Bind a Bash shell to TCP port 9001, limit access to hosts on the `192.168.0.0/24` network, and limit the maximum number of simultaneous connections to 3.

```
ncat --exec "/bin/bash" --max-conns 3 --allow 192.168.0.0/24 -l 9001 --keep-open
```

* Connect to smtphost:25 through a SOCKS4 server on port 1080.

```
ncat --proxy socks4host --proxy-type socks4 --proxy-auth user smtphost 25
```

* Create an HTTP proxy server on localhost/`127.0.0.1` port 8888.

```
ncat -l --proxy-type http localhost 8888
```

* Send a file over TCP port 9899 from HOST2 to HOST1:

```
HOST1$ ncat -l 9899 > outputfile
HOST2$ ncat HOST1 9899 < inputfile
```

* Send a file over TCP port 9899 from HOST1 to HOST2:

```
HOST1$ ncat -l 9899 < inputfile
HOST2$ ncat HOST1 9899 > outputfile
```
