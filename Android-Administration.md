# Table of Contents
* [Commands](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Android-Administration#commands)
* [Procedures](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Android-Administration#procedures)
* [Troubleshooting](https://github.com/frozenfoxx/frozenfoxx.github.io/wiki/Android-Administration#troubleshooting)

# Commands
* __adb__:  Android Debugger interface.
* __fastboot__:  flash interface for Android devices.

# Procedures
* Backup User Applications

> `adb backup -f /path/to/backup/myapp.ab -apk org.name.package.myapp`

> `adb backup -f /home/username/freeotp.ab -apk org.fedorahosted.freeotp`

* Backup All User Applications

> `adb backup -apk -shared -all -nosystem -f /path/to/backup/myuserapps.ab`

* List All Applications

> `adb shell 'pm list packages -f'`

> `adb shell 'pm list packages -f' | sed -e 's/.*=//' | sort`

* Extract a Backup File

> `( printf "\x1f\x8b\x08\x00\x00\x00\x00\x00" ; tail -c +25 [backup file] ) |  tar xfvz -`

> `dd if=[backup file] bs=24 skip=1 | openssl zlib -d > [backup target].tar`

* List All System Applications

> `adb shell 'pm list packages -f -s'`

> `adb shell 'pm list packages -f -s | sed -e 's/.*=//' | sort`

* List All Third Party Applications

> `adb shell 'pm list packages -f -3'`

> `adb shell 'pm list packages -f -3' | sed -e 's/.*=//' | sort`

* Restore a Backup

> `adb restore “/path/to/backup/myapp.ab”`

* Show Logs for a Service

> `adb shell logcat -s [Service]`

> `adb shell logcat -s BackupManagerService`

# Troubleshooting
* __Issue:__ when restoring backups you receive in the BackupManagerService the message `Wrong header version:  X` where X is a positive integer.
* __Solution:__ the backup file you've tried to restore is likely from a newer version of Android.  Open up the .ab file and in the header info for the file is the incorrect i
nteger.  Try a lower one, save the file, and restore again.
