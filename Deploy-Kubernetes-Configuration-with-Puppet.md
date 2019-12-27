# Overview
Kubernetes usually requires a configuration file to communicate with and control a cluster.  This file can be manually created but that means it's possible to be changed, lost, or destroyed easily.  Naturally we'd like to avoid that and to do so we can use Puppet with a template and Hiera.

# Components
To do this we need several components:
* Puppet
* Activesupport gem, version 4.1.14
* Kubeclient gem
* Hieradata-supplied values for a given node
* A template file for the `kubernetes.conf`
* Any certificate files if necessary
* User information
* Cluster information

# Template
This template should be in a generic location accessible by the Puppet codebase but not colliding with other pulled modules.  As such I recommend creating a directory `<repo base>/dist/assets/templates/` and placing this template within it.

_kubernetes.conf.erb_
```
apiVersion: v1
clusters:
- cluster:
<% @clusters.each do |cluster| -%>
<% cluster[1].each do |key, value| -%>
    <%= key %>:  <%= value %>
<% end -%>
  name:  <%= cluster[0] %>
<% end -%>
contexts:
<% @contexts.each do |context| -%>
- context:
<% context[1].each do |key, value| -%>
    <%= key %>:  <%= value %>
<% end -%>
  name:  <%= context[0] %>
<% end -%>
current-context: <%= @currentcontext %>
kind: Config
preferences: {}
users:
<% @users.each do |user| -%>
- name:  <%= user[0] %>
  user:
<% user[1].each do |key, value| -%>
    <%= key -%>:  <%= value %>
<% end -%>
<% end -%>
```

# Hieradata
This information is recommended to be located in a hieradata YAML file just for a given node so as not to be accidentally duplicated to all nodes in an infrastructure.

_nodefqdn.yaml_
```
---
assets::kubernetes::currentcontext: 'k8s-somewhere'
assets::kubernetes::clusters:
  k8s-somewhere:
    insecure-skip-tls-verify:   'true'
    server:                     'https://<server ip>'
assets::kubernetes::contexts:
  k8s-somewhere:
    cluster:                    'k8s-somewhere'
    user:                       'kubelet'
assets::kubernetes::users:
  kubelet:
    client-certificate:         '/path/to/cert.ert'
    client-key:                 '/path/to/key.key'
```

# Puppet Code
Naturally to drive this we're going to need some Puppet code!  Try this Kubernetes profile out to pull those values and supply them to the template as well as make sure the Kubeclient gem is installed in Puppet's Ruby:

_kubernetes.pp_
```
class profile::kubernetes::master {
  $clusters       = hiera_hash('assets::kubernetes::clusters')
  $contexts       = hiera_hash('assets::kubernetes::contexts')
  $currentcontext = hiera('assets::kubernetes::currentcontext')
  $users          = hiera_hash('assets::kubernetes::users')

  file { 'kubernetes.conf':
    ensure        => 'file',
    path          => '/etc/puppetlabs/puppet/kubernetes.conf',
    mode          => '0644',
    owner         => 'root',
    group         => 'root',
    content       => template('assets/kubernetes.conf.erb'),
  }

  package { 'activesupport':
    ensure          => 'installed',
    provider        => 'puppet_gem',
    install_options => [ '-v', '4.1.14' ],
  }

  package { 'kubeclient':
    ensure        => 'installed',
    provider      => 'puppet_gem',
  }
}
```

# Resultant Configuration
With the above accomplished press the `puppet agent --test` on the target node and let 'er rip!  You should see something along these lines:

_kubernetes.conf_
```
apiVersion: v1
clusters:
  - cluster:
    insecure-skip-tls-verify:  true
    server:  https://<server ip>
  name:  k8s-somewhere
contexts:
  - context:
    cluster:  k8s-somewhere
    user:  kubelet
  name:  k8s-somewhere
current-context: k8s-somewhere
kind: Config
preferences: {}
users:
  - name:  kubelet
    user:
      client-certificate:  /path/to/the/cert.cert
      client-key:  /path/to/the/key.key
```

# Troubleshooting
If the gems fail to install you may be missing the build utilities.  On Ubuntu/Debian this is in the `build-essential` and/or the `ruby-dev` packages and on RedHat this is typically in the `build-devel` package or similar.  This can be easily added to the profile above but I didn't want to assume anyone wanted those permanently a part of their profile.