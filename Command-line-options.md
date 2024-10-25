Table of Contents
=================
* [ 📚&nbsp; General options](#general)
* [ 📚&nbsp; Special options ](#special)
  * [📕&nbsp; Virus identification](#phamer)
  * [📕&nbsp; Taxonomy classification](#phagcn)
  * [📕&nbsp; Host prediction](#cherry)
  * [📕&nbsp; Lifestyle Prediction](#phatye)
  * [📗&nbsp; Contamination](#contamination)
  * [📘&nbsp; vOTU grouping](#vOTU)
  * [📙&nbsp; Phylogenetic tree](#Tree)



# Commands
Commands are issued as the first parameter on the command line and set the task to be run by the program.

The help options list can be printed on the console via:
```bash
phabox --help
```

We also listed the options below for your reference:


<a name="general"></a>
## 📚&nbsp; General options
The following parameters are common when running phabox2:

```
--task  
    Select a program to run:
    end_to_end    || Run phamer, phagcn, phatyp, and cherry once (default)
    phamer        || Virus identification
    phagcn        || Taxonomy classification
    phatyp        || Lifestyle prediction
    cherry        || Host prediction
    contamination || Contamination/proviurs detection
    votu          || vOTU grouping (ANI-based or AAI-based)
    tree          || Build phylogenetic trees based on marker genes

    For more options in specific tasks, please run:
        phabox2 --task [task] -h
        Example:
            phabox2 --task phamer -h
            phabox2 --task phagcn -h
    end_to_end task will not show the options but use all the parameters
            


--dbdir
    Path of downloaded phabox2 database directory (required)

--outpth    
    Rootpth for the output folder (required)
    All the results, including intermediate files and final predictions, are stored in this folder. 

--contigs
    Path of the input FASTA file (required)

--proteins 
    FASTA file of predicted proteins. (optional)

--midfolder
    Midfolder for intermediate files. (optional)
    This folder will be created within the --outpth to store intermediate files.

--len
    Filter the length of contigs || default: 3000
    Contigs with length smaller than this value will not proceed 

--threads   
    Number of threads to use || default: all available threads
```

<a name="special"></a>
## 📚&nbsp; Special options
**Please note that **end_to_end task will run phamer, phagcn, cherry, and phatyp together. Thus, each task's options can also be used for the end_to_end task.

The following parameters will be used in specific tasks:
<a name="phamer"></a>
### 📕&nbsp; PhaMer (Virus identification)

```
usage: phabox2 --task phamer [options]
```

**In-task options:**
```

--reject 
    Reject sequences in which the percent proteins aligned to known phages is smaller than the value. 
    Default: 10
    Range from 0 to 20
```
If the proportion is too low, the prediction for downstream analysis will be unreliable. 


<a name="phagcn"></a>
### 📕&nbsp; PhaGCN (Taxonomy)
```
Usage: phabox2 --task phagcn [options]
```

**In-task options:**

The options below are used to generate a network for virus-virus connections. 
The current parameters are optimized for the ICTV 2024 and are highly accurate for grouping genus-level vOTUs. 
When making changes, make sure you understand 100% what they are.

```
--aai
    Average amino acids identity  || default: 75 || range from 0 to 100 

--share
    Minimum shared number of proteins || default: 15 || range from 0 to 100

--pcov
    Protein-based coverage || default: 80 || range from 0 to 100

--draw
    Draw network examples for the query virus relationship. || default: N || Y or N

```
`--draw` is used to plot sub-networks containing the query virus. We use it to generate visualization for our web server. 
However, it will only print the top 10 largest sub-networks, so we do not recommend that users use it. 
We have provided the complete network for visualization (network_edges.tsv and network_nodes.tsv file)
please check it out via: [here](https://github.com/KennthShang/PhaBOX/wiki/Outputs#-outputs-for-specific-task) 

<a name="cherry"></a>
### 📕&nbsp; CHERRY (Host)
```
Usage: phabox2 --task cherry [options]
```

**In-task options:**

The options below are used to generate a network for virus-virus connections. 
The current parameters are optimized for the ICTV 2024 and are highly accurate for grouping genus-level vOTUs. 
When making changes, make sure you understand 100% what they are.
```
--aai
    Average amino acids identity  || default: 75 || range from 0 to 100 

--share
    Minimum shared number of proteins || default: 15 || range from 0 to 100

--pcov
    Protein-based coverage || default: 80 || range from 0 to 100

--draw
    Draw network examples for the query virus relationship. || default: N || Y or N
```
`--draw` is used to plot sub-networks containing the query virus. We use it to generate visualization for our web server. 
However, it will only print the top 10 largest sub-networks, so we do not recommend that users use it. 
We have provided the complete network for visualization (network_edges.tsv and network_nodes.tsv file)
please check it out via: [here](https://github.com/KennthShang/PhaBOX/wiki/Outputs#-outputs-for-specific-task) 


The options below are used to align contigs to CRISPRs.

```
--cpident
    Alignment identity for CRISPRs || default: 90 || range from 90 to 100

--cpident
    Alignment coverage for CRISPRs || default: 90 || range from 0 to 100

--blast
    BLAST program for CRISPRs || default: blastn || blastn or blastn-short
    blastn-short will lead to more sensitive results but require more time to execute the program 
```
The default parameters are optimized for predicting prokaryotic hosts for the virus with 98% accuracy (data from the NCBI RefSeq database). When making changes, make sure you understand 100% what they are.


<a name="phatye"></a>
### 📕&nbsp; PhaTYP (Lifestyle)

```
usage: phabox2 --task phatyp [options]
```

**In-task options:**
```
There are no additional options for lifestyle prediction. Only need to follow the general options.
```

<a name="contamination"></a>
### 📗&nbsp; Contamination
```
Usage: phabox2 --task contamination [options]
```
**In-task options:**

```
--sensitive   
    Sensitive when search for the prokaryotic genes || default: N ||  Y or N
    Y will lead to more sensitive results but require more time to execute the program
```

<a name="vOTU"></a>
### 📘&nbsp; vOTU grouping
```
Usage: phabox2 --task votu [options]
```
**In-task options:**

```
--mode
    Mode for clustering ANI based or AAI based || default: ANI || ANI or AAI
```
AAI-based options:
```
--aai
    Average amino acids identity for AAI based genus grouping || default: 75 || range from 0 to 100

--pcov
    Protein-level coverage for AAI based genus grouping || default: 80 || range from 0 to 100

--share
    Minimum shared number of proteins for AAI based genus grouping || default: 15 || range from 0 to 100

```
ANI-based options:
```
--ani
    Alignment identity for ANI-based clustering  || default: 95 || range from 0 to 100

--tcov
    Alignment coverage for ANI-based clustering || default: 85 || range from 0 to 100
```


<a name="Tree"></a>
### 📙&nbsp; Pylogenetic tree
```
Usage: phabox2 --task tree [options]
```

**In-task options:**

```
--marker
    A list of markers used to generate tree || default: terl portal
    You can choose more than one marker to generate the tree from below:
    
    The marker genes were obtained from the RefSeq 2024:
        endolysin      || 91 percent prokaryotic virus have endolysin
        holin          || 75 percent prokaryotic virus have holin
        head           || 77 percent prokaryotic virus have marjor head
        portal protein || 84 percent prokaryotic viruses have portal
        terl           || 92 percent prokaryotic viruses have terminase large subunit

        Using combinations of these markers can improve the accuracy of the tree 
        But will decrease the number of sequences in the tree.


--mcov
    Alignment coverage for matching marker genes || default: 50 || range from 0 to 100

--mpident
    Alignment identity for matching marker genes || default: 25 || range from 0 to 100

--msa
    Whether run msa || default: N || Y or N
    Y will run msa for the marker genes using mafft
    But this will require more time to execute the program

--tree
    Whether build a tree || default: N || Y or N
    Y will generate the tree based on the marker genes using FastTree
    But this will require more time to execute the program
```
