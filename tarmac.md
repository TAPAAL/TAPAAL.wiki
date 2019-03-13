<code>
mkdir tarmac-trunk
cd tarmac-trunk
mkdir src
bzr branch lp:tarmac

#Install build tools python
./setup.py build

sudo -s
export PYTHONPATH=/data/software/tarmac/tarmac-trunk/lib/python2.7/site-packages/
./setup.py install --prefix /data/software/tarmac/tarmac-trunk

</code>