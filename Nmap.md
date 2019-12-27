[Nmap](https://nmap.org/) is a free and open source network scanner.  It has an amazing amount of depth and can be of great assistance in network reconaissance.

# Table of Contents
* [Use](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Nmap#use)
* [Options](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Nmap#options)
* [Scripts](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Nmap#scripts)
* [Operations](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Nmap#operations)
  * [Script Operations](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Nmap#script-operations)

# Use
Most scans with nmap will take the following form:

> nmap \<scan type\> \<options\> \<IP\> \<ports\>

The *IP* can be either a single (*192.168.1.1*), range (*192.168.1-5.1*), or network (*192.168.1.0/24*).  The *ports* are specified in the same manner with a preceeding `-p` if being used.

# Options
* `--packet-trace`: traces the packet traffic.
* `--reason`: if a port is detected open, describes why it is determined open.
* `-oG -`: single line, grep-able output.  __Note:__ does *not* include script output.
* `-oG <filename>`: single line, grep-able output to a file.  __Note:__ does *not* include script output.
* `-O`: operating system fingerprinting.
* `-Pn`: ignore ping, assume host is up anyway.
* `-sU`: perform UDP scan.
* `--script <filename>|<category>|<directory>|<expression>[,...]`: load a script from a filename, a category, a directory, or expression.
* `--top-ports=<number of ports, 1+>`: scan only the top X most interesting ports.

# Scripts
* dns-service-discovery
* nbstat
* smb-check-vulns.nse
* smb-enum-users.nse
* smb-os-discovery.nse

# Operations
* __Ping scan:__ `nmap -sP [IP]`
* __ARP Ping scan:__ `nmap -n -PR [IP]`
* __TCP connect scan:__ `nmap -sT [IP]`
* __TCP connect scan with port range:__ `nmap -sT [IP] -p 1-65535`
* __TCP connect scan with version information:__ `nmap -sT -sV [IP]`
* __Kitchen Sink:__ `nmap -A`

## Script Operations
* Check vulnerabilities on port 445.

```
nmap --script=smb-check-vulns.nse -p 445 --script-args=unsafe=1 [target]
```

* NetBios/Bonjour Name.

```
nmap -sU -p 137,5353 --script nbstat,dns-service-discovery [target]
```
