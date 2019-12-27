[Facter](https://github.com/puppetlabs/facter) is a component of [Puppet](https://puppet.com) that collects and displays system facts.

# Usage
Normally Facter is used automatically as a part of a Puppet run, but can be manually invoked for usage either by other programs or for testing.

* __List facts:__ `facter`
* __List specific facts:__ `facter [path].[to].[fact]`
 * *Examples*:
 * `facter os.name`
 * `facter os.distro.codename`
 * `facter networking.ip`