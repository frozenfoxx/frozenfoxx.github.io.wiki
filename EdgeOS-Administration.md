EdgeOS is the custom operating system that runs on [Ubiquiti](https://www.ubnt.com/) routing and switching devices.  It was forked from VyOS.  A complete [guide](https://dl.ubnt.com/guides/edgemax/EdgeOS_UG.pdf) to the commands is maintained by [Ubiquiti](https://www.ubnt.com/) and is available free for download.

# Files
* __Configuration:__ `/config/config.boot`

# Commands
## Operational Mode
* __Show Information:__ `show`
  * __Examples__
  * `show interfaces`:  display information about the network interfaces.
  * `show firewall`:  display information about the firewall.
  * `show service`:  display information about all services.
  * `show dns`:  display DNS information.

## Configuration Mode
* __Commit active configuration:__ `commit`
* __Remove a key:__ `delete`
  * __Examples__
  * `delete service dns forwarding listen-on eth2.2`:  delete a DNS forwarding listen on `eth2.2`.
* __Discard configuration changes:__ `discard`
* __Enter Configuration Mode:__ `configure`
* __Exit to Operational Mode:__ `exit`
* __Save active configuration to default:__ `save`
* __Set variable:__ `set`
* __Show variable:__ `show`

# Operations

# Troubleshooting
* __Problem:__  DNS forwarding seems to use incorrect servers.
* __Solution:__ Log into the CLI and issue `show dns forwarding nameservers`.  This will show a list of the servers as they are actually being used.