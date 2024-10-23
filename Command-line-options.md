Table of Contents
=================
* [ 📘&nbsp; General options](#general)
* [ 📘&nbsp; Special options ](#special)
  * [🏷️&nbsp; Virus identification](#phamer)
  * [🏷️&nbsp; Taxonomy classification](#phagcn)
  * [🏷️&nbsp; Host prediction](#cherry)
  * [🏷️&nbsp; Lifestyle Prediction](#phatye)
  * [🏷️&nbsp; Contamination](#contamination)



# Commands
Commands are issued as the first parameter on the command line and set the task to be run by the program.

The full options list can be print on the console via:
```bash
phabox --help
```
A screenshot of the log looks like:
```bash
usage: phabox2 [-h] [--task TASK] [--dbdir DBDIR] [--outpth OUTPTH] 
                    [--contigs CONTIGS] [--proteins PROTEINS]
                    [--midfolder MIDFOLDER] [--threads THREADS]
                    [--len LEN] [--reject REJECT] [--aai AAI] 
                    [--share SHARE] [--pcov PCOV]
                    [--pident PIDENT] [--cov COV] 
                    [--blast BLAST] [--sensitive SENSITIVE] 
                    [--draw DRAW]

·····
```

We also listed the options below for your reference:


<a name="general"></a>
## 📘&nbsp; General options
The following parameters are common when running phabox2:
```
- `--task`       
     
Select a program to run || default: end_to_end
- end_to_end
- phamer
- phagcn
- phatyp
- cherry
- contamination


- `--dbdir`       
     
Path of downloaded phabox2 database directory. || required

- `--outpth`      
        
Rootpth for the output folder. || required
All the results, including intermediate files and final predictions, are stored in this folder. 

- `--contigs`  
 
Path of the input FASTA file || required

- `--threads`     

Number of threads to use || default: use ALL the threads

- `--proteins`   

FASTA file of predicted proteins. || optional
If you provide the protein files, it will largely reduce the running time. 
But please ensure the protein file is in a prodigal format, which is Accession_idx 
(Accession is the contig accession, and idx is the index of protein) 

- `--midfolder`   

Midfolder for intermediate files. This folder will be created within the `--outpth` || optional

- `--len`

Filter the length of contigs. || default: 3000
Contigs with length smaller than this value will not proceed 
```

<a name="special"></a>
## 📘&nbsp; Special options
The following parameters will be used in specific task:

<a name="phamer"></a>
### 🏷️&nbsp; PhaMer (Identification)

```
usage: phabox2 --task phamer [options]
```

```
- `--reject`       
Reject sequences in which the percent proteins aligned to known phages is smaller than the value. 
|| default: 10 || range from 0 to 20
```
If the proportion is too low, the prediction will be unreliable for taxonomy, host, and lifestyle prediction. 

<a name="phagcn"></a>
### 🏷️&nbsp; PhaGCN (Taxonomy)
```
usage: phabox2 --task phagcn [options]
```


The options below are used to generate a network for virus-virus connections. The current parameters are optimized for the ICTV 2024 and are highly accurate for grouping genus-level vOTUs. When making changes, make sure you understand 100% what they are.

```
- `--aai`   

Average amino acids identity  || default: 75 || range from 0 to 100 

- `--share`    

Minimum shared number of proteins || default: 15 || range from 0 to 100

- `--pcov`    

Protein-based coverage || default: 80 || range from 0 to 100

- `--draw`   

Draw network examples for the query virus relationship. || default: N || Y or N 

```
`Draw` is used to plot sub-networks containing the query virus. We use it to generate visualization for our web server. However, it will only print the top 10 largest sub-networks, so we do not recommend that users use it. We have provided the complete network for visualization (network_edges.tsv and network_nodes.tsv file); please check it out [here](https://github.com/KennthShang/PhaBOX/wiki/Outputs#-outputs-for-specific-task) 

<a name="cherry"></a>
### 🏷️&nbsp; CHERRY (Host)
```
usage: phabox2 --task cherry [options]
```

The options below are used to generate a network for virus-virus connections. The current parameters are optimized for the ICTV 2024 and are highly accurate for grouping genus-level vOTUs. When making changes, make sure you understand 100% what they are.
```
- `--aai`   

Average amino acids identity  || default: 75 || range from 0 to 100 

- `--share`    

Minimum shared number of proteins || default: 15 || range from 0 to 100

- `--pcov`    

Protein-based coverage || default: 80 || range from 0 to 100

- `--draw`    

Draw network examples for the query virus relationship. || default: N || Y or N
```
`Draw` is used to plot sub-networks containing the query virus. We use it to generate visualization for our web server. However, it will only print the top 10 largest sub-networks, so we do not recommend that users use it. We have provided the complete network for visualization (network_edges.tsv and network_nodes.tsv file); please check it out [here](https://github.com/KennthShang/PhaBOX/wiki/Outputs#-outputs-for-specific-task) 



The options below are used to align contigs to CRISPRs. 

```
- `--pident`    

Alignment identity for CRISPRs || default: 90 || range from 90 to 100

- `--cov`  

Alignment coverage for CRISPRs || default: 90 || range from 0 to 100

- `--blast`    

BLAST program for CRISPRs || default: blastn || blastn or blastn-short
blastn-short will lead to more sensitive results but require more time to execute the program 
```
The default parameters are optimized for predicting prokaryotic hosts for the virus with 98% accuracy (data from the NCBI RefSeq database). When making changes, make sure you understand 100% what they are.


<a name="phamer"></a>
### 🏷️&nbsp; PhaTYP (Lifestyle)

```
usage: phabox2 --task phatyp [options]
```

There are no additional options for lifestyle prediction. Only need to check the general options.

<a name="contamination"></a>
### 🏷️&nbsp; Contamination
```
usage: phabox2 --task contamination [options]
```


```
- `--sensitive`   

Sensitive search for the prokaryotic genes || default: N ||  Y or N
Y will lead to more sensitive results but require more time to execute the program
```
