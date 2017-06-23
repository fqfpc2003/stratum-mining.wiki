sudo apt-get install python-twisted python-mysqldb python-dev python-setuptools python-memcache python-simplejson python-pylibmc

sudo easy_install -U distribute

git clone https://github.com/fqfpc2003/litecoin_scrypt.git

git clone https://github.com/fqfpc2003/stratum-mining.git

git clone https://github.com/ahmedbodi/stratum.git

cd stratum-mining
git submodule init
git submodule update

cd externals/litecoin_scrypt

sudo python setup.py install

cd ~
cd stratum-mining/externals/stratum

sudo python setup.py install

cd ~
cp stratum-mining/conf/config_sample.py stratum-mining/conf/config.py

vi stratum-mining/conf/config.py

cd stratum-mining

twistd -ny launcher.tac