To build a CRITs development environment, you can follow the [installation instructions](https://github.com/crits/crits/blob/master/README.md) and setup CRITs on the platform of your choosing. Alternatively, you can hopefully speed up this process by using our provided [Vagrant](https://www.vagrantup.com/) setup.

## Getting started

To build a CRITs development environment, you need to install both
[Vagrant](http://www.vagrantup.com/downloads.html) and
[VirtualBox](https://www.virtualbox.org/wiki/Downloads), and clone the
code repository locally.

```
git@github.com:crits/crits.git
```

Change directories into your newly cloned copy of the repository. Starting the Vagrant machine is as simple as running:

```
vagrant up
```

This can take 10-15 minutes, since it requires downloading a Vagrant base box (the first time only), and then building and provisioning a new machine with dependencies using both apt-get and pip.