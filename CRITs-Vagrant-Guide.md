To build a CRITs development environment, you can follow the [installation instructions](https://github.com/crits/crits/blob/master/README.md) and setup CRITs on the platform of your choosing. In hopes of making it even easier to get started developing for CRITs, we have added support to run a local virtual machine, managed by [vagrant](http://www.vagrantup.com/) and provisioned by [salt](http://www.saltstack.com/).

While salt can be used to configure and maintain production systems, as well as handle deploying updates, our current vagrant and salt setup focuses only on building a local development environment. It does not automate away all of the installation pains, but instead focuses purely on CRITs dependencies at this point in time. Essentially, once vagrant is done building the system, a developer should be able to start at the "[install the codebase locally](https://github.com/crits/crits#installing-the-codebase-1)" step.

## Getting started

To build a CRITs development environment, you need to install both
[Vagrant](http://www.vagrantup.com/downloads.html) and
[VirtualBox](https://www.virtualbox.org/wiki/Downloads), and clone the
code repository locally.

```
git@github.com:crits/crits.git
```

Change directories into your newly cloned copy of the repository and initialize git submodules:

```
git submodule init
git submodule update
```

The git submodule is to include the [mongodb salt formula](https://github.com/saltstack-formulas/mongodb-formula).

Starting the Vagrant machine is as simple as running:

```
vagrant up
```

This can take 10-15 minutes, since it requires downloading a Vagrant base box (the first time only), and then building and provisioning a new machine with dependencies using both apt-get and pip.

You should see output along the lines of:

```
Summary
-------------
Succeeded: 46
Failed:     1
-------------
Total:     47
```

...when salt finished provisioning the system. If you see one error, don't worry. It's UPX being strange. (Hey, salt (or should we blame UPX) is not perfect!)

You can then run `vagrant ssh` to SSH to the development VM and continue with the CRITs setup! Note that your local CRITs repo will be automatically synced to the guest machine at `/vagrant`.

You can run runserver via `python manage.py runserver 10.10.6.100:8888` and connect via your host's browser.

## Vagrant and Web Proxies

It looks like [vagrant-proxyconf](https://github.com/tmatilai/vagrant-proxyconf) enables vagrant machines to function behind conventional web proxies. It can [read from your host's environment variables](https://github.com/tmatilai/vagrant-proxyconf#environment-variables), which enables us to keep static configuration out of the code or Vagrantfile.

To install vagrant-proxyconf, run:

```
vagrant plugin install vagrant-proxyconf
```

... from your host. You should be able to export your network's proxy configuration using environment variables; for example:

```
export VAGRANT_HTTP_PROXY="http://proxy.example.com:8080"
export VAGRANT_HTTPS_PROXY="https://proxy.example.com:8080"
```

By doing this, vagrant will propagate your proxy configuration into the newly created vagrant virtual machine, allowing apt and pip to properly fetch packages.

For historical purposes, you can refer to the [original pull request](https://github.com/crits/crits/pull/118) that added support for vagrant and salt.