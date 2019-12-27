# Overview
Solaris has a pretty different interface from Linux.  As such some of the stranger commands are hard to find or even know they exist.  This is a quick compilation of commonly-useful and even not-all-that-useful ones that an admin unfortunate enough to be dumped in a Solaris environment may need for survival.

# Commands
* __~.:__  halts a running command.  Often used to end a ''tip hardwire'' session.
* __~#:__  resets system.  Used when Sun keyboard is not present (in which case you'd use Stop-A).
* __#.:__  drops to Advanced Lights Out Manager (ALOM).  This may also be called the System Controller (sc>) since Sun/Oracle changes names of that stuff pretty often.
* __cfgadm:__  allows reconfiguration of attached disks.  Can be used to force disassociation and reassociation of devices.
 *Typical Options*:
:  *-al:*  shows the scsi bus configuration
:  *-c unconfigure <controller>::<device>:*  unconfigures the specified device (run devfsadm –C afterward)
 `# cfgadm –c unconfigure c3::c3t9d0`
:  *-c configure <controller>::<device>:*  configures the specified device (run devfsadm afterward)
 `# cfgadm –c configure c3::c3t9d0`

* __cpio -icdv "*" < myfile.cpio:__  where the switches i,c,d,v mean (respectively) read an archive, unexplained, create directories as needed, verbose.

* __devfsadm:__  configure new devices without rebooting.
 *Typical Options*:
:  *-C:* clears stale device paths

* __dhtadm:__ manages the DHCP service configuration table, dhcptab.
: *Typical Options:*
: *-C:*  Creates the DHCP table 
: *-A:*  Adds a symbol or macro definition to the DHCP table 
: *-M:*  Modifies an existing symbol or macro definition 
: *-D:*  Deletes a symbol or macro definition 
: *Example:*
 dhtadm -A -m aruba -d ':Timeserv=10.0.0.10 10.0.0.11:DNSserv=10.0.0.1:'

* __dumpadm:__  configure the Operating System crash dump.
: *Typical Options:*
: *-d:*  configure dedicated dump device
: *Example:*
 dumpadm –d /dev/dsk/c0t0d0s4

* __if_mpadm:__  changes the operational status of interfaces in a IPMP (multipathing) group.
: *Typical Options:*
: *-d:*  disable an interface in the group
: *-r:*  re-enable an interface in the group

* __kstat:__  displays kernel statistics
: *Typical Options:*
:  *-p:*  displays parseable output instead of table output
: *Example:*
`kstat –p |grep ce`

* __localeadm:__  manages the locales on the system.
: *Typical Options:*
:  *-a:*  adds locales to the system.
:  *-l:*  lists the locales installed.
:  *-d:*  specifies the directory to scan for locales (used with –a).
: *Example:*
`localeadm –a nam –d /cdrom`

* __modinfo:__  prints a list of all currently loaded kernel modules.
* __mt:__  controls the magnetic tape drive.
: *Typical Options:*
:  *-f:*  specify raw tape device (ex. /dev/rmt/0).
: *Commands:*
:  *asf <count>:* to position tape after <count-1> EOF (end of file) mark
:  *bsf <count>:* to skip backward over <count> EOF marks
:  *fsf <count>:* to skip forward over <count> EOF marks
: *rewind*
: *status*
: *erase*
: *Example:*
`mt -f /dev/rmt/0n rewind`
`mt –f /dev/rmt/0n asf 5`

* __nvram:_  nvram is used to run custom scripts during the boot process.  nvram operations are performed from the boot prom.
:* __printenv nvramrc:__ display current nvram script
:* __set-defaults:__ set nvram to the default value
:* _nvedit:__ edit nvram (Ctrl+C to complete edit)
:*__nvstore:__ saves the nvram after being edited
* __pkgadd -d:__  adds packages to the system.  –d allows for specification of the package.

* __pntadm:__  manages networks and IP address tables for DHCP.
:''Typical Options'':
:''-C'':  creates the DHCP table
:''-A'':  adds an entry to the DHCP table
:''-M'':  modifies an entry made to the DHCP table
:''-L'':  list all configured DHCP networks
:''-P'':  views changes made to the DHCP table
:''-D'':  deletes an entry from the DHCP table
:''-r'':  uses the supplied datastore resource, not the default database
:''-p'':  uses the supplied path, not the default path

*'''prtconf –vp''':  displays system configuration.
:''Typical Operations'':
:''prtconf  |grep Mem'':  print the total detected memory in a system.

*'''psrinfo & psradm''':  displays and changes the status of the processors
:''Example'':
 sinfra01:/# psrinfo
 0       on-line   since 06/28/01 20:26:15
 1       on-line   since 06/28/01 20:26:18
 2       on-line   since 06/28/01 20:26:18
 3       on-line   since 06/28/01 20:26:18
 sinfra01:/#
 
 psradm –f 1 (takes processor #1 off-line)
 psradm –n 1 (puts processor #1 on-line)

*'''boot -r''':  From boot prom, reboot reconfigure.
*'''reboot -- -r''':  From OS, reboot reconfigure.

*'''raidctl''':  RAID hardware control (from SUN).  To list RAID volumes: -l

*'''rmformat''':  allows formatting of removable rewritable media.

*'''rsc-config''':  runs the initial configuration and setup questions for RSC.  During the process it will also reset the primary user account/password.  It is prompt-based.  Afterward it will be necessary (if using RSC via the serial port in the RSC card) to change the default serial device output settings in the OpenBoot PROM.  This can be accomplished as such:
# #eeprom input-device=rsc-console
# #eeprom output-device=rsc-console

*'''rscadm''':  allows control over the configuration of RSC.
:''rscadm resetrsc –s'':  performs a soft reset of the RSC hardware

*'''showrev''':  displays system revision information such as hostname, hosted, and release.
:''Typical Operations'':
:''showrev'': displays basic information about the system
:''showrev –a'': displays above plus patches installed

*'''smc''':  open GUI Sun Management Console.  This can be used to view Enhanced Storage.

*'''snoop''':  capture and inspect network packets.
:''Basic Usage'': snoop –d hme0 (snoop interface hme0)
:''Helpful usage'': snoop –d hme0 |grep –v TELNET > file.txt  (Excludes telnet traffic and writes to a text file)

*'''stmsboot''':  stmsboot controls multipathing software for all Fibre Channel ports on hosts running Solaris 10.
:''Typical Operations'':
:''stmsboot –e'':  enables multipathing on Fibre Channel ports.  System must be restarted.
:''stmsboot –d'':  disable multipathing.  This uncomments “mpxio-disable=”yes”” in /kernel/drv/fp.conf
:''stmsboot –u'':  update multipathing config using changes in /kernel/drv/fp.conf
:''Example'':
 These are the devices that should have multipathing enabled – all other devices will be disabled:
 /devices/pci@8,600000/SUNW,qlc@1/fp@0,0
 /devices/pci@8,600000/SUNW,qlc@2/fp@0,0
 Edit /kernel/drv/fp.conf with these lines:
 mpxio-disable="yes";
 name="fp" parent="/pci@8,600000/SUNW,qlc@1" port=0 mpxio-disable="no";
 name="fp" parent="/pci@8,600000/SUNW,qlc@1" port=0 mpxio-disable="no";
 stmsboot -u

*'''sysdef''':  output system definition in tabular form, everything from hardware devices to modules loaded.
:''Typical Options'':
:''-i'':  prints information from /dev/kmem

*'''svcadm''':  Change a service (ex.svcadm disable sendmail)
:''Typical Operations'':
:*''clear <service>'':  restores a service.
:*''enable | disable <service>'':  starts/stops a service.
:*''milestone –t all'':  goes to the multiuser state.
:*''restart <service>'':  restarts a service.
:*''svcadm refresh <service>'':  refresh a service.
:*''-t'':  temporarily change a service state (ie. it will revert to previous behavior upon next system start).
:*''-r'':  start all dependencies

* __svcs:__  lists services running on system. (Can also run inetadm or svcs -a)
:  Typical Operations:
:  *-p <service>:*  verifies the state of a service.
:  *-l <service>:*  shows the status of a service.
:  *-a:*  list all services installed on the system.
:  *-D milestone/multi-user:*  display the services that are dependent on the multi-user milestone.
:  *-d milestone/multi-user:default:*  display the services that the multi-user milestone is dependent on.
:  *-xv:*  request information about a hung service.

= Solaris X11 Redirection = 
X11 supports display redirection.  In order to accomplish this, in a respective shell change the DISPLAY variable to <IP address of the receiver>:0.0.  For example, in csh this would be $setenv DISPLAY 127.0.0.1:0.0
* __xhost:__  To support X11 redirection the listening machine must have the sending machine’s IP/hostname allowed.  To do this type, “xhost +<IP or hostname>.” To disable trusting X11 redirects from this host type, “xhost -<IP or hostname>.”
* __Xsession:__  open a Common Desktop Environment (CDE) on another machine.  Make sure to export DISPLAY first.