## Fresh install on vagrant box (ubuntu/xenial64)

Install apt packages
```bash
sudo apt update
sudo apt install -y gcc python3-dev python3-venv
```

Clone the repo
```bash
git clone https://github.com/cwf2/mta_summer_2018
cd mta_summer_2018
```

Install Python packages (using venv)
```bash
python3 -m venv env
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

## On Raspbian

In addition to above, also required:

```bash
pip install wheel
sudo apt install libatlas-base-dev
```