# Structure
```
/etc/
  salt/
    cloud.profiles.d/
      [profiles].conf
```

# Operations
* __Create an instance from a profile:__ `salt-cloud -p [profile name]`
* __Destroy an instance:__ `salt-cloud -d [node name]`