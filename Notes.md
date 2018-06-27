## Fresh install on vagrant box (ubuntu/xenial64)

```bash
sudo apt-get install -y \
    virtualenv
    gcc
    python3-dev

git clone https://github.com/cwf2/mta_summer_2018
cd mta_summer_2018
virtualenv -p python3 env
. env/bin/activate

pip install cltk
```