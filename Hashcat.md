[Hashcat](https://hashcat.net/hashcat/) is an advanced password recovery tool.  It utilizes OpenCL and CUDA but with the proper drivers (notably Beignet for Intel) can also be used in CPU mode as well.

# Usage
Commands are of the form:

> [hashcatbin] [-m mode] [-a attack] [string|file] [mask]

The [mode](https://hashcat.net/wiki/doku.php?id=example_hashes) can be found both at the Hashcat site and from `hashcat -h`.  The [mask](https://hashcat.net/wiki/doku.php?id=mask_attack) is optional but highly recommended as it dramatically assists in discovery.

Recovered passwords are placed by default in the `hashcat.pot` file located along with the binaries and are in the form `SomeGiantHash:plaintext`.

# Operations
* `hashcat64.bin -m 0 -a 3 --increment --increment-min 4 --increment-max 6 hash.txt ?a?a?a?a?a?a?a?a`
  * `-m 0`: set the hashtype to MD5.
  * `-a 3`: set the attack type to, "mask attack."
  * `--increment`: set to incremental mode so it will progressively try longer lengths.
  * `--increment-min` & `--increment-max`: sets the bounds for increment attack length.
  * `hash.txt`: file containing the hashes.
  * `?a?a?a?a?a?a?a?a`: mask of "all" for every character up to eight characters.

* `hashcat64.bin -m 1400 -a 3 'SomeGiantHash' ?u?l?d?d?s`
  * Break a SHA256 hash with a mask that matches `[A-Z][a-z][0-9][0-9][\?%$@#\^\*\(\)\[\];:]`.
  * `-m 1400`: set the hashtype to SHA256.
  * `-a 3`: set the attack type to, "mask attack."