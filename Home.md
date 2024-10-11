# Welcome to the PhaBOX wiki!


## 🚀&nbsp; Quick Start
*Note*: we suggest you install all the packages using conda (both [miniconda](https://docs.conda.io/en/latest/miniconda.html) and [Anaconda](https://anaconda.org/) are ok).

### Prepare the database and environment
1. When you use PhaBOX for the first time, please follow the commands below:
```bash
# install environment
conda create -n phabox2 phabox=2.0 -c bioconda -c conda-forge -c pytorch -c jyshang2

# Downloading the tool
git clone https://github.com/KennthShang/PhaBOX.git

# Pre-built binary
cd PhaBOX
chmod -x phabox2 # add to your path if needed

# Downloading the database
gdown  --id 1hjACPsIOqqcS5emGaduYvYrCzrIpt2_9

unzip phabox2_database.zip  > /dev/null
```

2. Then, you only need to activate your 'phabox2' environment before using phabox next time.
```bash
conda activate phabox2
```

## 📊&nbsp; Simple Usage

### Run all pipelines in one command:

```
# example
phabox2 --task end_to_end --dbdir [PATH_TO_PHABOX_DATABASE] \
        --outpth  example_output \
        --contigs example.fa \
        --threads 40

python PhaBOX/phabox2 --task end_to_end --dbdir PhaBOX/database/ \
        --outpth example_output \
        --contigs example.fa \
        --threads 40
```
Detailed usage can be found in the [Options](https://github.com/KennthShang/PhaBOX/wiki/Outputs)

**NOTE:** We highly recommend you review our [Tutorial](https://github.com/KennthShang/PhaBOX/wiki/Tutorial). This will help you quickly get started and understand the usage of phabox2.




