# Overview
[Calibre](https://calibre-ebook.com/) is an all-in-one, open source eBook library manager.  It operates in two modes, Client and Server.

# Server
Calibre in a server capacity is an excellent option for larger maintenance of your library, such as a central one for a network.

## Installation
On Ubuntu there's both a `calibre` package and a Linux installer in Python provided by the group (`sudo -v && wget -nv -O- https://raw.githubusercontent.com/kovidgoyal/calibre/master/setup/linux-installer.py | sudo python -c "import sys; main=lambda:sys.stderr.write('Download failed\n'); exec(sys.stdin.read()); main()"`).

* install *xvfb*
* install *imagemagick*
* Create a directory structure for the library (example:  *\<NFS Mount\>/Documents/Books/*)
* `sudo ln -s <library> /var/lib/calibre`

## Procedures
### Add incoming books
* Add all books to the `incoming` directory created earlier.
* Switch to the `calibre` user.
* Run `xvfb-run calibredb add /var/lib/calibre/incoming/ -r --with-library /var/lib/calibre && rm /var/lib/calibre/incoming/*`
