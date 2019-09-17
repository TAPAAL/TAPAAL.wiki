# Tarmac build system configuration

Setup notes

``` bash
mkdir tarmac-trunk
cd tarmac-trunk
mkdir src
bzr branch lp:tarmac

#Install build tools python
 sudo apt-get install python-setuptools
./setup.py build

sudo -s
export PYTHONPATH=/data/software/tarmac/tarmac-trunk/lib/python2.7/site-packages/
./setup.py install --prefix /data/software/tarmac/tarmac-trunk

``` 

``` bash
runTarmac
#(changes location of config file and cred file)
export PYTHONPATH=/data/software/tarmac/tarmac-trunk/lib/python2.7/site-packages/
export TARMAC_CONFIG_HOME="/data/tarmac-config"
/data/software/tarmac/tarmac-trunk/bin/tarmac merge


touch tarmac.conf

Janitor login in bzr? 

``` 