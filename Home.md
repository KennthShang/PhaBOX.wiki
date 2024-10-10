# Welcome to the PhaBOX wiki!


## 🚀&nbsp; Quick Start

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

# Downloading the database and models
gdown  --id 1hjACPsIOqqcS5emGaduYvYrCzrIpt2_9
gdown  --id 1E94ii3Q0O8ZBm7UsyDT_n06YekNtfV20

unzip phagesuite_database.zip  > /dev/null
unzip phagesuite_parameters.zip  > /dev/null
```

2. Then, you only need to activate your 'phabox2' environment before using phabox next time.
```bash
conda activate phabox2
```

## 📊&nbsp; Simple Usage

### Run all pipelines in one command:

```
# if you add the phabox in your path
phabox2 [-h] [--task TASK] [--dbdir DBDIR] [--parampth PARAMPTH] [--rootpth ROOTPTH] 
             [--contigs CONTIGS] [--proteins PROTEINS] [--out OUT] [--midfolder MIDFOLDER] 
             [--threads THREADS] [--len LEN] [--reject REJECT] [--aai AAI] 
             [--share SHARE] [--pcov PCOV] [--pident PIDENT] [--cov COV] 
             [--blast BLAST] [--sensitive SENSITIVE] [--draw DRAW]

# if not
python [PATH_TO_PHABOX_FOLDER]/phabox2 [-h] [--task TASK] [--dbdir DBDIR] [--parampth PARAMPTH] [--rootpth ROOTPTH] 
             [--contigs CONTIGS] [--proteins PROTEINS] [--out OUT] [--midfolder MIDFOLDER] 
             [--threads THREADS] [--len LEN] [--reject REJECT] [--aai AAI] 
             [--share SHARE] [--pcov PCOV] [--pident PIDENT] [--cov COV] 
             [--blast BLAST] [--sensitive SENSITIVE] [--draw DRAW]

# example
phabox2 --task end_to_end --dbdir [PATH_TO_PHABOX_DATABASE] \
        --parampth [PATH_TO_PHABOX_PARAMPTH] \
        --rootpth example_output \
        --contigs example.fa \
        --threads 40

python PhaBOX/phabox2 --task end_to_end --dbdir PhaBOX/database/ \
        --parampth PhaBOX/parameters \
        --rootpth example_output \
        --contigs example.fa \
        --threads 40
```

Detailed usage can be found in the [Command line options]


