## Fresh install on vagrant box (ubuntu/xenial64)

Install apt packages
```bash
sudo apt-get install -y \
    virtualenv
    gcc
    python3-dev
    python3-tk
```

Clone the repo
```bash
git clone https://github.com/cwf2/mta_summer_2018
cd mta_summer_2018
```

Install Python packages (using virtualenv)
```bash
virtualenv -p python3 env
. env/bin/activate
pip install cltk MyCapytain gensim sklearn matplotlib
```

Run setup scripts
```bash
bin/setup_0.init_cltk.py
bin/setup_1.dl_texts.py
bin/setup_2.extract_texts.py
```

Main pipeline
```bash
bin/lemmatize.py
bin/sample.py
```