[Vagrant](https://www.vagrantup.com/) is a tool for managing developer environments, making it easy to create fresh, clean virtual machines for testing and developing programs like CRITs. 

The CRITs repository contains a [Vagrantfile](../blob/master/Vagrantfile) to make it easy to quickly stand up a VM for CRITs development, testing, or evaluation. The goal is to closely follow the existing [installation process](../blob/master/README.md#installation), which assumes you already have a physical or virtual machine to install CRITs in. Vagrant takes care of creating (and managing the entire lifecycle of) the your CRITs development VM.

## Getting Started

To get started developing with CRITs using the Vagrant VM:

1. Download and install [Vagrant](http://www.vagrantup.com/downloads.html) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads).

1. Clone the CRITs code repository. If you've forked CRITs in anticipation of making a pull request, use the URL of your fork instead.
  ```
  $ git clone git@github.com:crits/crits.git
  ```

1. Change directories into the cloned repository and create the Vagrant machine. 
  ```
  $ cd crits
  $ vagrant up
  ```
  This will download the base Ubuntu VM (a "box" in Vagrant terminology) if you don't already have it, build the CRITs VM, and run the [bootstrap](../blob/master/script/bootstrap) script to install dependencies and initialize some data in CRITs. This can take between 5 and 15 minutes, not including the time to download the Vagrant box.
  
  When Vagrant has finished, there are a couple steps you still need to complete, which aren't suited to Vagrant's default provisioning process, since they require your input. The provisioning script tells you what these are, but they're included below as well.

1. Install [Fabric](http://www.fabfile.org/) and the [fabtools](http://fabtools.readthedocs.org/) utility library, preferably inside a [virtualenv](http://virtualenv.readthedocs.org/en/latest/). This needs to be done on your host machine, not on the CRITs virtual machine.
  ```
  $ pip install fabric fabtools
  ```
  For more information about installing Python packages, see the [Python Packaging User Guide](https://packaging.python.org/en/latest/installing.html).

1. Create the first admin user via Fabric.
  ```
  $ fab vagrant create_admin_user
  ```
  Make sure to keep track of the password automatically created by CRITs for this user. You can change it later.

1. Run CRITs.
  ```
  $ fab vagrant runserver
  ```

1. In a browser on your host machine, navigate to [http://localhost:8080/](http://localhost:8080/). Vagrant has automatically set up a forwarded port from 8080 on your host machine to 8080 on the CRITs Vagrant VM, which has CRITs listening on that port. You should be able to log in with the username and password you created earlier. 

1. Back in the terminal, you can use Ctrl-C to exit the Django runserver. You can re-run the `fab vagrant runserver` command at any point to start CRITs again.

1. From here, you should continue to follow the regular [CRITs setup procedures](Home#basic-information), including [adding services](Adding-services-to-CRITs). 

## More information

If you're having problems with Vagrant or Fabric, be sure to check their documentation. If you're having problems with CRITs-related issues, there's information about Google Groups and IRC channels dedicated to CRITs at the bottom of the [home page](https://crits.github.io/).

### Vagrant and Web Proxies

There is an excellent plugin for Vagrant, [vagrant-proxyconf](https://github.com/tmatilai/vagrant-proxyconf), which allows Vagrant machines to function behind conventional web proxies. To install vagrant-proxyconf, run the following command from your host.
```
$ vagrant plugin install vagrant-proxyconf
```
Vagrant-proxyconf can [read specific environment variables](https://github.com/tmatilai/vagrant-proxyconf#environment-variables), meaning that no changes to the CRITs code or Vagrantfile are required. You should be able to export your network's proxy configuration using some variation of the command below. These commands can also be added to your shell's `.profile` so you don't have to enter them every time you open a new terminal.
```
export VAGRANT_HTTP_PROXY="http://proxy.example.com:8080"
export VAGRANT_HTTPS_PROXY="https://proxy.example.com:8080"
```
**OR**
```
export VAGRANT_HTTP_PROXY=$HTTP_PROXY
export VAGRANT_HTTPS_PROXY=$HTTPS_PROXY
```
By doing this, Vagrant will propagate your proxy configuration into the newly created vagrant virtual machine, allowing the bootstrap script to download dependencies through the proxy.