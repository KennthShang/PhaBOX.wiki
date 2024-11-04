## 🚀&nbsp; Quick Start
*Note*: we suggest you install all the packages using conda (both [miniconda](https://docs.conda.io/en/latest/miniconda.html) and [Anaconda](https://anaconda.org/) are ok).

### Prepare the database and environment
1. When you use PhaBOX for the first time, please follow the commands below:
```bash
# install environment
conda create -n phabox2 phabox=2.1.3 -c jyshang2 -c bioconda -c conda-forge -y

# Downloading the database using wget (or go to the release page)
wget https://github.com/KennthShang/PhaBOX/releases/download/v2/phabox_db_v2.zip

unzip phabox_db_v2zip > /dev/null
```

2. Then, you only need to activate your 'phabox2' environment before using phabox next time.
```bash
conda activate phabox2
```

### Upgrading PhaBOX

if you have installed PhaBOX2 before and want to ensure your PhaBOX2 is in the latest version, please try:

```
conda activate phabox2
conda update phabox -c jyshang2
```


## 📊&nbsp; Simple Usage

### Run all pipelines in one command:
You can also replace the path with any absolute path

```
# usage
phabox2 --help

# example
phabox2 --task end_to_end --dbdir phabox_db_v2/ \
        --outpth  output_folder \
        --contigs input_contigs.fa \
        --threads 40
```
Detailed usage can be found in the [Options](https://github.com/KennthShang/PhaBOX/wiki/Command-line-options)

**NOTE:** We highly recommend you review our [Tutorial](https://github.com/KennthShang/PhaBOX/wiki/Tutorial). This will help you quickly get started and understand the usage of phabox2.


**NOTE:** If you are in mainland CHINA, please click the button to download the [database](https://github.com/KennthShang/PhaBOX/releases/download/v2/phabox_db_v2.zip) via your browser. Then upload it to your HPC.


## 🧭&nbsp; Installing phabox2 in developer mode
The installation below will keep your PhaBOX in the latest state (but not the stable version if the PhaBOX is under maintenance). 
For the person with the courage to try something new, but please take responsibility for yourself 🙈

```
git clone https://github.com/KennthShang/PhaBOX.git
cd PhaBOX
conda env create -f  phabox2.yml -n phabox2 -y

conda activate phabox2
python -m pip install . -vv

# test
phabox2 --help
```


