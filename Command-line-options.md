# Commands
Commands are issued as the first parameter on the command line and set the task to be run by the program.

The full options list can be print on the console via:
```bash
phabox --help
```
A screenshot of the log looks like:
```bash
usage: phabox2 [-h] [--task TASK] [--dbdir DBDIR] [--outpth OUTPTH] [--contigs CONTIGS] [--proteins PROTEINS]
               [--midfolder MIDFOLDER] [--threads THREADS] [--len LEN] [--reject REJECT] [--aai AAI] [--share SHARE] [--pcov PCOV]
               [--pident PIDENT] [--cov COV] [--blast BLAST] [--sensitive SENSITIVE] [--draw DRAW]

·····
```

We also listed the options below for your reference:



## ✏️&nbsp; General options
The following parameters are common when running phabox2:

- `--task`       
     
Select a program from end_to_end, phamer, phagcn, phatyp, cherry, or contamination to run. || **default: end_to_end**

- `--dbdir`       
     
Path of downloaded phabox2 database directory. || **required**

- `--outpth`      
        
Rootpth for the output folder. All the results, including intermediate files and final predictions, are stored in this folder. || **required**

- `--contigs`   
Path of the input FASTA file || **required**

- `--threads`     

Number of threads to use || **default: use ALL the threads by calling os.cpu_count()**

- `--proteins`   

FASTA file of predicted proteins. If you provide the protein files, it will largely reduce the running time. But please ensure the protein file is in a prodigal format, which is Accession_idx (Accession is the contig accession, and idx is the index of protein) || **optional**

- `--midfolder`   

Midfolder for intermediate files. This folder will be created within the `--outpth` || (optional)

- `--len`

Filter the length of contigs. Contigs with length smaller than this value will not be proceed || **default: 3000**


## ✏️&nbsp; Special options
The following parameters will be used in specific task:

#### PhaMer (Identification)
- `--reject`       
Reject sequences in which the percent proteins aligned to known phages is smaller than the value. If the proportion is too low, the prediction will be really unreliable for taxonomy, host, and lifestyle prediction. || **default: 10** || range from 0 to 20

#### PhaGCN (Taxonomy) & CHERRY (Host)
The options below are used to generate a network for virus-virus connections. The current parameters are optimized for the ICTV 2024 and are highly accurate for grouping genus-level vOTUs. When making changes, make sure you understand 100% what they are.

- `--aai`   

Average amino acids identity  || **default: 75** || range from 0 to 100 

- `--share`    

Minimum shared number of proteins || **default: 45** || range from 0 to 100

- `--pcov`    

Protein-based coverage || **default: 80** || range from 0 to 100

- `--draw`    

Draw network examples for the query virus relationship. This is the command for plotting sub-networks containing the query virus. We use it to generate visualization for our web server. However, it will only print the top 10 largest sub-networks, so we do not recommend that users use it. We have provided the complete network for visualization (network_edges.tsv and network_nodes.tsv file); please check it out [here](https://github.com/KennthShang/PhaBOX/wiki/Outputs#-outputs-for-specific-task) || **default: N** || Y or N

#### CHERRY (Host)
The options below are used to align contigs to CRISPRs. The current parameters are optimized for predicting prokaryotic hosts for the virus with 98% accuracy (data from the NCBI RefSeq database). When making changes, make sure you understand 100% what they are.

- `--pident`    

Alignment identity for CRISPRs || **default: 90** || range from 90 to 100

- `--cov`  

Alignment coverage for CRISPRs || **default: 90** || range from 0 to 100

- `--blast`    

BLAST program for CRISPRs, blastn-short will lead to more sensitive results but require more time to execute the program || **default: blastn** || blastn or blastn-short

#### Contamination
- `--sensitive`   
 
Sensitive search for the prokaryotic genes || **default: N** ||  Y or N


