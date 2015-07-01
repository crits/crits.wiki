Kudos to Rob for writing this guide!

# CRITs Installation on Red Hat Enterprise Linux (and probably CentOS) #
## Notes and Prerequisites ##
* * *
* Official CRITs installation instructions can be found here: [https://github.com/crits/crits](https://github.com/crits/crits).
* Some familiarity with Linux is expected. Thus, some commands (like when to "cd" and where to "wget" or "untar" files) are intentionally left out to keep this guide concise.
* Install RHEL - this guide was written for RHEL 6.5 x64 minimal installation.
* Configure the system with Internet access. 
* Setup Red Hat subscription for the system.
* Configure iptables as required for your needs. Port 443 is needed, and possibly 80 as well. Reference to iptables can be found here: [http://wiki.centos.org/HowTos/Network/IPTables](http://wiki.centos.org/HowTos/Network/IPTables)


## Configure RHEL Package Repositories ##
* * *
```
yum install wget.x86_64
wget http://download.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
rpm -ivh epel-release-6-8.noarch.rpm
yum install yum-utils.noarch
yum-config-manager --enable rhel-6-server-optional-rpms
yum clean all
yum makecache
```

## Install Helpful Packages ##
* * *
Development tools is probably required for a lot of things in this guide anyway.
```
yum install man.x86_64 mlocate.x86_64
yum groupinstall "Development tools"
```

## Python Configuration ##
* * *
RHEL comes with Python 2.6, but CRITs requires Python 2.7. It is ill-advised to upgrade the system's version of Python, so we need to setup a Python 2.7 virtual environment for CRITs to run in. Helpful references for how/why we do this are found here:

* [https://www.digitalocean.com/community/tutorials/how-to-set-up-python-2-7-6-and-3-3-3-on-centos-6-4](https://www.digitalocean.com/community/tutorials/how-to-set-up-python-2-7-6-and-3-3-3-on-centos-6-4)
* [https://www.digitalocean.com/community/tutorials/common-python-tools-using-virtualenv-installing-with-pip-and-managing-packages](https://www.digitalocean.com/community/tutorials/common-python-tools-using-virtualenv-installing-with-pip-and-managing-packages)

### Install Dependencies for Python/pip/virtualenv ###
```
yum install zlib-dev openssl-devel sqlite-devel bzip2-devel ncurses.x86_64 ncurses-devel.x86_64 gdbm.x86_64 gdbm-devel.x86_64 readline.x86_64 readline-devel.x86_64
```

### Install Python 2.7 ###
Be sure to use "make altinstall" instead of "make install" to avoid replacing the existing Python 2.6 binary.
```
wget https://www.python.org/ftp/python/2.7.8/Python-2.7.8.tgz
tar -zxf Python-2.7.8.tgz
cd Python-2.7.8
./configure --enable-shared LDFLAGS="-Wl,-rpath=/usr/local/lib"
make
make altinstall
```

### Install pip ###
```
wget https://pypi.python.org/packages/source/s/setuptools/setuptools-5.7.tar.gz
tar -zxf setuptools-5.7.tar.gz
python2.7 setup.py install
curl https://raw.githubusercontent.com/pypa/pip/master/contrib/get-pip.py | python2.7 -
```

### Install the virtualenv module and create/activate the Python 2.7 virtual environment for CRITs to use ###
```
pip install virtualenv
virtualenv /usr/CRITsVirtualEnv
source /usr/CRITsVirtualEnv/bin/activate
```

## CRITs Dependencies ##
* * *
### Setup the CRITs directory and clone the git repositories ###
```
mkdir /data
mkdir /data/db
cd /data
git clone https://github.com/crits/crits.git
git clone https://github.com/crits/crits_dependencies.git
```

### Install the dependencies of the CRITs dependencies ###
```
yum install libyaml.x86_64 libyaml-devel.x86_64 ucl.x86_64 ucl-devel.x86_64 libxml2.x86_64 libxml2-devel.x86_64 libxslt.x86_64 libxslt-devel.x86_64
```

### Fix errors in the CRITs dependency installer script and then run the script ###
```
cd /data/crits_dependencies
sed -ie 's/p7zip-9\.20\.1-2\.el6\.rf\.x86_64\.rpm/p7zip-9\.20\.1-2\.el6\.x86_64\.rpm/' install_dependencies.sh
sed -ie 's/\smatplotlib/ python-matplotlib.x86_64/' install_dependencies.sh
./install_dependencies.sh
```

### Install other CRITs dependencies that have manual installation procedures ###
#### M2Crypto ####
```
git clone https://github.com/M2Crypto/M2Crypto
./fedora_setup.sh build
./fedora_setup.sh install
```
#### PIL ####
```
yum install libjpeg.x86_64 libjpeg-devel.x86_64 zlib.x86_64 zlib-devel.x86_64 freetype.x86_64 freetype-devel.x86_64 lcms2-devel.x86_64
pip install PIL --allow-external PIL --allow-unverified PIL
```
#### mod_wsgi ####
```
yum install httpd-devel.x86_64
wget http://modwsgi.googlecode.com/files/mod_wsgi-3.4.tar.gz
tar -zxf mod_wsgi-3.4.tar.gz
./configure --with-python=/usr/CRITsVirtualEnv/bin/python
make
make install
```
### Adjust TCP server parameters ###
```
echo 1 > /proc/sys/net/ipv4/tcp_tw_reuse
echo 1 > /proc/sys/net/ipv4/tcp_tw_recycle
echo "echo 1 > /proc/sys/net/ipv4/tcp_tw_reuse" >> /etc/rc.local
echo "echo 1 > /proc/sys/net/ipv4/tcp_tw_recycle" >> /etc/rc.local
```

### Setup the MongoDB database ###
```
cd /data/crits/contrib/mongo/UMA/
./mongod_start.sh
```

## Setup CRITs ##
* * *
```
adduser crits
usermod -G crits apache
touch /data/crits/logs/crits.log
chmod 664 /data/crits/logs/crits.log
chgrp -R crits /data/crits/logs
cp /data/crits/crits/config/database_example.py /data/crits/crits/config/database.py
```

Edit /data/crits/crits/config/database.py as necessary. In particular, set the SECRET_KEY value to the output of the following Python commands or manage.py (used in the next step) will not work correctly.
```
python
from django.utils.crypto import get_random_string as grs
print grs(50, 'abcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*(-_=+)')
```

```
cd /data/crits
python manage.py create_default_collections
```

Make note of the temporary password created in the following step as you will use it when you first login.
```
python manage.py users -a -u <userid> -f <fname> -l <lname> -e <email>
python manage.py setconfig allowed_hosts "<ip>,<hostname>,<fqdn>,<etc>"
```

Configure Apache.
```
service httpd stop
cd /data/crits/extras
cp rhel_httpd.conf /etc/httpd/conf/httpd.conf
cp rhel_ssl.conf /etc/httpd/conf.d/ssl.conf
```

Fix errors in the CRITs Apache configuration files. Especially make sure you don't miss the part about WSGIPythonPath or you will lose days of your life troubleshooting.
```
sed -ie 's/^WSGIPythonPath\s\/data\/crits$//' /etc/httpd/conf.d/ssl.conf
echo -e WSGIPythonPath /data/crits:/usr/CRITsVirtualEnv/lib/python2.7/site-packages | sudo tee -a /etc/httpd/conf/httpd.conf
```

Creating a self-signed certificate is bad, m'kay.
```
openssl req -new > new.cert.csr
openssl rsa -in privkey.pem -out new.cert.key
openssl x509 -in new.cert.csr -out new.cert.cert -req -signkey new.cert.key -days 3650
cp new.cert.cert /etc/pki/tls/certs/crits.crt
cp new.cert.key /etc/pki/tls/private/crits.plain.key
```

Configure SELinux
```
yum -y install policycoreutils-python
chown -R mongodb:mongodb /data/db /data/logs
semanage fcontext -a -t mongod_var_lib_t '/data/db(/.*)?'
semanage fcontext -a -t mongod_log_t '/data/logs(/.*)?'
chown apache:apache /data/crits/logs/crits.log
semanage fcontext -a -t httpd_sys_content_t /data/crits
semanage fcontext -a -t httpd_sys_content_t '/data/crits/extras/www(/.*)?'
semanage fcontext -a -t httpd_sys_script_exec_t /data/crits/django.wsgi
semanage fcontext -a -t httpd_sys_script_exec_t '/data/crits/crits(/.*)?'
semanage fcontext -a -t httpd_sys_rw_content_t '/data/crits/logs/crits.log'
restorecon -Rv /data/db /data/logs /data/crits
```

Start apache
```
service httpd start
```

## Done! Browse to [https://IP_or_hostname/crits](https://IP_or_hostname/crits) to begin using CRITs ##

## Troubleshooting ##
* * * 
### HTTP 403 ###
Ensure SELinux is configured appropriately (beyond the scope of this guide). For testing, SELinux can be set to permissive mode:
```
setenforce 0
```

### HTTP 500 ###
mod_wsgi.so needs to be compiled for Python 2.7 (not the system default Python 2.6), verify it with this command:
```
ldd /usr/lib64/httpd/modules/mod_wsgi.so
```

mod_wsgi.so needs to be imported by Apache. Verify */etc/httpd/conf.d/wsgi.conf* exists and has this:
```
LoadModule wsgi_module modules/mod_wsgi.so
```

If using a Python virtual environment (which you are if you followed this guide), the Apache WSGIPythonPath directive needs to have the path to the web application (/data/crits) as well as to the Python virtualenv site-packages directory (separated by colon). Within */etc/httpd/conf/httpd.conf* ensure the following line is present:
```
WSGIPythonPath /data/crits:/usr/CRITsVirtualEnv/lib/python2.7/site-packages
```

### Web Server Not Responding ###
* I'm going to assume you've checked that Apache is actually running, so next verify that iptables is configured to allow connections on 80/443.

### Miscellaneous ###
A **lot** of issues stem from the fact that RHEL requires Python 2.6 and CRITs requires Python 2.7. Verify that the myriad of dependencies and modules have all been configured and compiled for the Python 2.7 binary. Installing any Python module with *yum* will automatically link the module to the 2.6 installation of Python, so it's critical to instead use *pip* while the Python 2.7 virtual environment is active, or install modules manually from source by configuring/compiling for the Python 2.7 installation.