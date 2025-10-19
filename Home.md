## 🚀&nbsp; Quick Start
*Note*: we suggest you install all the packages using conda (both [miniconda](https://docs.conda.io/en/latest/miniconda.html) and [Anaconda](https://anaconda.org/) are ok).

### 🧭&nbsp; Prepare the database and environment
1. If you are using PhaBOX2 for the first time, please follow the commands below:
```bash
# install environment
conda create -n phabox2 phabox=2.1.12 -c conda-forge -c bioconda -y
conda activate phabox2
conda install aragorn -c bioconda
pip install joblib==1.5.1 scikit-learn==1.3.2

# install the latest scripts （v2.1.13）
conda install git -y
git clone https://github.com/KennthShang/PhaBOX.git
cd PhaBOX
python  -m pip install .
cd ..

# You can remove the PhaBOX folder once it is installed
rm -rf PhaBOX

# Downloading the database using wget (or go to the release page)
## Please upgrade the database from 2 to 2.1 if you used PhaBOX before.
wget https://github.com/KennthShang/PhaBOX/releases/download/v2/phabox_db_v2_1.zip
unzip phabox_db_v2_1.zip > /dev/null
```

2. Then, you only need to activate your 'phabox2' environment before using phabox next time.
```bash
conda activate phabox2
# test
phabox2 --help
```

🧭&nbsp; Upgrading PhaBOX
> [!IMPORTANT]
> 
> If you did not upgrade the database from v2 to v2.1, please also update it as below:
> ```
> wget https://github.com/KennthShang/PhaBOX/releases/download/2.1.0/phabox_db_v2_1.zip
> ```
> Sometimes we may upgrade our codes to provide new modules or fix some issues. if you have installed PhaBOX2 before and want to ensure your PhaBOX2 is in the latest version, please try:
>```
>git clone https://github.com/KennthShang/PhaBOX.git
>cd PhaBOX
>python  -m pip install .
>cd ..
># you can remove the PhaBOX folder once it is installed
>rm -rf PhaBOX
>```
>The update log can be found via [Updates](https://github.com/KennthShang/PhaBOX/wiki/Update-logs) and specific release can be found via: [Release](https://github.com/KennthShang/PhaBOX/releases)


**NOTE:** If you are in mainland CHINA, please click the button to download the [database](https://github.com/KennthShang/PhaBOX/releases/download/v2/phabox_db_v2_1.zip) via your browser. Then upload it to your HPC.

## 📊&nbsp; Simple Usage

### Run all pipelines in one command:
You can also replace the path with any absolute path

```
# usage
phabox2 --help

# example
phabox2 --task end_to_end --dbdir phabox_db_v2_1/ \
        --outpth  output_folder \
        --contigs input_contigs.fa \
        --threads 40
```
Detailed usage can be found in the [Options](https://github.com/KennthShang/PhaBOX/wiki/Command-line-options)

**NOTE:** We highly recommend you review our [Tutorial](https://github.com/KennthShang/PhaBOX/wiki/Tutorial). This will help you quickly get started and understand the usage of phabox2.

**NOTE: If you get stuck at the step of "Solving environment: ". You can check to this [issue](https://github.com/KennthShang/PhaBOX/issues/50) for reference.


## 🔒&nbsp; Installing phabox2 in primitive ways
For the person who cannot install PhaBOX as a package. Please try to install the following dependencies one by one:

```
# install dependencies
conda create --name phabox2 python=3.10
conda activate phabox2
conda config --add channels bioconda
conda install diamond=0.9.14 blast=2.16.0 mcl fasttree=2.1.11 kcounter=0.1.1 mafft=7.525
conda install numpy=1.26.4 pandas=2.2.3 networkx=3.4.2 seaborn-base=0.13.2 biopython=1.84 tqdm=4.66.5 scipy=1.14.1
conda install datasets transformers pytorch triton accelerate prodigal-gv
conda install joblib=1.5.1 scikit-learn=1.3.2

# install phabox binary 
git clone https://github.com/KennthShang/PhaBOX.git
cd PhaBOX
python  -m pip install . -vv
cd ..
# you can remove the PhaBOX folder once it is installed
rm -rf PhaBOX

# test
phabox2 --help

# Do not forget to download the database using wget (or go to the release page)
wget https://github.com/KennthShang/PhaBOX/releases/download/v2/phabox_db_v2_1.zip
unzip phabox_db_v2_1.zip > /dev/null
```