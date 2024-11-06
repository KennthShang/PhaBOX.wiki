## 🚀&nbsp; Quick Start
*Note*: we suggest you install all the packages using conda (both [miniconda](https://docs.conda.io/en/latest/miniconda.html) and [Anaconda](https://anaconda.org/) are ok).

### Prepare the database and environment
1. When you use PhaBOX for the first time, please follow the commands below:
```bash
# install environment
conda create -n phabox2 jyshang2::phabox -c bioconda -c conda-forge -y

# Downloading the database using wget (or go to the release page)
wget https://github.com/KennthShang/PhaBOX/releases/download/v2/phabox_db_v2.zip
unzip phabox_db_v2zip > /dev/null
```

2. Then, you only need to activate your 'phabox2' environment before using phabox next time.
```bash
conda activate phabox2
# test
phabox2 --help
```


## 🧭&nbsp; Installing phabox2 without private channel
The installation below will not download any packages from private channel (`-c jyshang2`) but also keep your PhaBOX in the latest state. 
For the person who only wants to install PhaBOX directly from the public channel. Please try

```
conda create --name phabox2 python=3.10
conda activate phabox2
conda install diamond=0.9.14 blast=2.16.0 mcl fasttree=2.1.11 kcounter=0.1.1 mafft=7.525
conda install numpy=1.26.4 pandas=2.2.3 networkx=3.4.2 seaborn-base=0.13.2 biopython=1.84 tqdm=4.66.5 scipy=1.14.1
conda install datasets transformers pytorch triton accelerate prodigal-gv


# you can remove the PhaBOX folder once it is installed
git clone https://github.com/KennthShang/PhaBOX.git
cd PhaBOX
python  -m pip install . -vv
cd ..

# test
phabox2 --help

# Downloading the database using wget (or go to the release page)
wget https://github.com/KennthShang/PhaBOX/releases/download/v2/phabox_db_v2.zip
unzip phabox_db_v2zip > /dev/null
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


### Upgrading PhaBOX

if you have installed PhaBOX2 before and want to ensure your PhaBOX2 is in the latest version, please try:

```
# you can remove the PhaBOX folder once it is installed
git clone https://github.com/KennthShang/PhaBOX.git
cd PhaBOX
python  -m pip install . -vv
cd ..
```

The update log can be found via [Updates](https://github.com/KennthShang/PhaBOX/wiki/Update-logs) and specific release can be found via: [Release](https://github.com/KennthShang/PhaBOX/releases)

