Table of Contents
=================
* [ 📚&nbsp; General options](#general)
* [ 📚&nbsp; Special options ](#special)
  * [📕&nbsp; Virus identification](#phamer)
  * [📕&nbsp; Taxonomy classification](#phagcn)
  * [📕&nbsp; Host prediction](#cherry)
  * [📕&nbsp; Lifestyle prediction](#phatye)
  * [📕&nbsp; Protein annotation](#phavip)
  * [📕&nbsp; End to end](#end)
  * [📗&nbsp; Contamination](#contamination)
  * [📘&nbsp; vOTU grouping](#vOTU)
  * [📙&nbsp; Phylogenetic tree](#Tree)



# Commands
Commands are issued as the parameter on the command line and set the task to be run by the program.

The help options list can be printed on the console via:
```bash
# help for general options
phabox2 --help

# help for specific options
phabox2 --task [task] -h

#Example:
phabox2 --task phamer -h
phabox2 --task phagcn -h
```

We also listed the options below for your reference:


<a name="general"></a>
## 📚&nbsp; General options
The following parameters are common when running phabox2:


<pre>
<b style="color:blue;">--task</b>
    Select a program to run:
    end_to_end    || Run phamer, phagcn, phatyp, phavip, and cherry once (default)
    phamer        || Virus identification
    phagcn        || Taxonomy classification
    phatyp        || Lifestyle prediction
    cherry        || Host prediction
    phavip        || Protein annotation
    contamination || Contamination/proviurs detection
    votu          || vOTU grouping (ANI-based or AAI-based)
    tree          || Build phylogenetic trees based on marker genes


<b style="color: blue;">--dbdir</b>
    Path of downloaded phabox2 database directory (required)

<b style="color: blue;">--outpth</b> 
    Rootpth for the output folder (required)
    All the results, including intermediate files and final predictions, are stored in this folder. 

<b style="color: blue;">--contigs</b>
    Path of the input FASTA file (required)

<b style="color: blue;">--proteins </b>
    FASTA file of predicted proteins. (optional)

<b style="color: blue;">--midfolder</b>
    Midfolder for intermediate files. (optional)
    This folder will be created within the --outpth to store intermediate files.

<b style="color: blue;">--len</b>
    Filter the length of contigs || default: 3000
    Contigs with length smaller than this value will not proceed 

<b style="color: blue;">--threads</b>  
    Number of threads to use || default: all available threads

<b style="color: blue;">--cov</b>
    Minimum DIAMOND alignment coverage for both query and subject proteins (percent) || default: 50
    Applies to end_to_end, phamer, phagcn, phatyp, cherry, phavip, and votu in AAI mode.
</pre>

<a name="special"></a>
## 📚&nbsp; Special options
<p><strong>Please note that</strong> end_to_end task will run phamer, phagcn, cherry, phatyp, and phavip together. Thus, each task's options can also be used for the end_to_end task.</p>
<p>In addition, prediction with <strong>non-virus</strong> and <strong>low-confidence</strong> will not be used in the following taxonomy, host, and lifestyle prediction tasks.</p>

The following parameters will be used in specific tasks:
<a name="phamer"></a>
### 📕&nbsp; PhaMer (Virus identification)

```
usage: phabox2 --task phamer [options]
```

**In-task options:**
<pre>

<b style="color: blue;">--reject </b>
    Reject sequences in which the percent proteins aligned to known phages is smaller than the value. 
    Default: 10
    Range from 0 to 20

<b style="color: blue;">--cov</b>
    Minimum DIAMOND alignment coverage for both query and subject proteins (percent) || default: 50
</pre>
If the proportion is too low, the prediction for downstream analysis will be unreliable. 


<a name="phagcn"></a>
### 📕&nbsp; PhaGCN (Taxonomy)
<pre>
Usage: phabox2 --task phagcn [options]
</pre>

**In-task options:**

The options below are used to generate a network for virus-virus connections. 
The current parameters are optimized for the ICTV 2024 and are highly accurate for grouping genus-level vOTUs. 
When making changes, make sure you understand 100% what they are.

<pre>
<b style="color: blue;">--aai</b>
    Average amino acids identity  || default: 75 || range from 0 to 100 

<b style="color: blue;">--share</b>
    Minimum shared number of proteins || default: 15 || range from 0 to 100

<b style="color: blue;">--pcov</b>
    Protein-based coverage || default: 80 || range from 0 to 100

<b style="color: blue;">--cov</b>
    Minimum DIAMOND alignment coverage for both query and subject proteins (percent) || default: 50

<b style="color: blue;">--draw</b>
    Draw network examples for the query virus relationship. || default: N || Y or N

</pre>
`--draw` is used to plot sub-networks containing the query virus. We use it to generate visualization for our web server. 
However, it will only print the top 10 largest sub-networks, so we do not recommend that users use it. 
We have provided the complete network for visualization (network_edges.tsv and network_nodes.tsv file)
please check it out via: [here](https://github.com/KennthShang/PhaBOX/wiki/Outputs#-outputs-for-specific-task) 

<a name="cherry"></a>
### 📕&nbsp; CHERRY (Host)
<pre>
Usage: phabox2 --task cherry [options]
</pre>

**In-task options:**

The options below are used to generate a network for virus-virus connections. 
The current parameters are optimized for the ICTV 2024 and are highly accurate for grouping genus-level vOTUs. 
When making changes, make sure you understand 100% what they are.
<pre>
<b style="color: blue;">--aai</b>
    Average amino acids identity  || default: 75 || range from 0 to 100 

<b style="color: blue;">--share</b>
    Minimum shared number of proteins || default: 15 || range from 0 to 100

<b style="color: blue;">--pcov</b>
    Protein-based coverage || default: 80 || range from 0 to 100

<b style="color: blue;">--cov</b>
    Minimum DIAMOND alignment coverage for both query and subject proteins (percent) || default: 50

<b style="color: blue;">--draw</b>
    Draw network examples for the query virus relationship. || default: N || Y or N
</pre>
`--draw` is used to plot sub-networks containing the query virus. We use it to generate visualization for our web server. 
However, it will only print the top 10 largest sub-networks, so we do not recommend that users use it. 
We have provided the complete network for visualization (network_edges.tsv and network_nodes.tsv file)
please check it out via: [here](https://github.com/KennthShang/PhaBOX/wiki/Outputs#-outputs-for-specific-task) 

The options below are used to predict Host based on MAGs.

<pre>
<b style="color: blue;">--bfolder</b>
    Path to the folder that contains MAGs || default: None

<b style="color: blue;">--magonly</b>
    Only predicting host based on the provided MAGs: Y or N || default: N
    Y will only predict the host based on the provided MAGs
    N will predict the host based on the MAGs and the reference database
</pre>

The options below are used to align contigs to CRISPRs.

<pre>
<b style="color: blue;">--cpident</b>
    Alignment identity for CRISPRs || default: 90 || range from 90 to 100

<b style="color: blue;">--ccov</b>
    Alignment coverage for CRISPRs || default: 90 || range from 0 to 100

<b style="color: blue;">--blast</b>
    BLAST program for CRISPRs || default: blastn || blastn or blastn-short
    blastn-short will lead to more sensitive results but require more time to execute the program 
</pre>

The options below are used to align contigs to MAGs to find prophages.

<pre>
<b style="color: blue;">--prolen</b>
    Minimum alignment length for prophage || default: 1000 || range from 0 to 100000
</pre>

The options below is used to add GTDB-based taxonomy annotation for prediction

<pre>
<b style="color: blue;">--bgtdb</b>
    Path to the GTDB tsv file of the MAGs || default: None
</pre>

The default parameters are optimized for predicting prokaryotic hosts for the virus with 98% accuracy (data from the NCBI RefSeq database). When making changes, make sure you understand 100% what they are.


<a name="phatye"></a>
### 📕&nbsp; PhaTYP (Lifestyle)

<pre>
usage: phabox2 --task phatyp [options]
</pre>

**In-task options:**
<pre>
<b style="color: blue;">--cov</b>
    Minimum DIAMOND alignment coverage for both query and subject proteins (percent) || default: 50
</pre>


<a name="phavip"></a>
### 📕&nbsp; PhaVIP (annotation)
**Please note that** running task `end_to_end`, `phamer`, `phagcn`, `phatyp`, and `cherry`, will automatically run `phavip`. The output files are the same.

<pre>
usage: phabox2 --task phavip [options]
</pre>

**In-task options:**
<pre>
<b style="color: blue;">--cov</b>
    Minimum DIAMOND alignment coverage for both query and subject proteins (percent) || default: 50
</pre>

<a name="end"></a>
### 📕&nbsp; End to End (run the abovementioned tools once)

<pre>
usage: phabox2 --task end_to_end [options]
</pre>

**In-task options:**

The end-to-end task allow to skip the PhaMer(virus identification). 
If users already have the viral contigs as their inputs, they can run end-to-end task using `--skip Y` to skip the virus identification


<pre>
<b style="color: blue;">--skip</b>  
    Whether you want to skip the viruses identification (PhaMer) || default: N || Y or N
</pre>
However, please noted that the default parameters is `--skip N`. We also added a log output that tells the user that PhaMer detected no viruses and stopped the following pipelines in the end-to-end task in  `--skip N` condition.


<a name="contamination"></a>
### 📗&nbsp; Contamination
<pre>
Usage: phabox2 --task contamination [options]
</pre>
**In-task options:**

<pre>
<b style="color: blue;">--sensitive</b>  
    Sensitive when search for the prokaryotic genes || default: N ||  Y or N
    Y will lead to more sensitive results but require more time to execute the program
</pre>

<a name="vOTU"></a>
### 📘&nbsp; vOTU grouping
<pre>
Usage: phabox2 --task votu [options]
</pre>
**In-task options:**

<pre>
<b style="color: blue;">--mode</b>  
    Mode for clustering ANI based or AAI based || default: ANI || ANI or AAI
</pre>

AAI-based options:
<pre>
<b style="color: blue;">--cov</b>
    Minimum DIAMOND alignment coverage for both query and subject proteins (percent) || default: 50

<b style="color: blue;">--aai</b>  
    Average amino acids identity for AAI based genus grouping || default: 75 || range from 0 to 100

<b style="color: blue;">--pcov</b>  
    Protein-level coverage for AAI based genus grouping || default: 80 || range from 0 to 100

<b style="color: blue;">--share</b>  
    Minimum shared number of proteins for AAI based genus grouping || default: 15 || range from 0 to 100

</pre>

ANI-based options:
<pre>
<b style="color: blue;">--ani</b>
    Alignment identity for ANI-based clustering  || default: 95 || range from 0 to 100

<b style="color: blue;">--tcov</b>
    Alignment coverage for ANI-based clustering || default: 85 || range from 0 to 100
</pre>


<a name="Tree"></a>
### 📙&nbsp; Pylogenetic tree
<pre>
Usage: phabox2 --task tree [options]
</pre>

**In-task options:**

<pre>
<b style="color: blue;">--marker</b>
    A list of markers used to generate tree || default: terl portal
    You can choose more than one marker to generate the tree from below:
    
    The marker genes were obtained from the RefSeq 2024:
        endolysin      || 91% prokaryotic virus have endolysin
        holin          || 75% prokaryotic virus have holin
        head           || 77% prokaryotic virus have marjor head
        portal         || 84% prokaryotic viruses have portal
        terl           || 92% prokaryotic viruses have terminase large subunit

        Using combinations of these markers can improve the accuracy of the tree 
        But will decrease the number of sequences in the tree.


<b style="color: blue;">--mcov</b>
    Alignment coverage for matching marker genes || default: 50 || range from 0 to 100

<b style="color: blue;">--mpident</b>
    Alignment identity for matching marker genes || default: 25 || range from 0 to 100

<b style="color: blue;">--msa</b>
    Whether run msa || default: N || Y or N
    Y will run msa for the marker genes using mafft
    But this will require more time to execute the program

<b style="color: blue;">--msadb</b>
    Whether run msa with database || default: Y || Y or N
    Y will run msa on the detected marker genes with the database
    N will run msa on the detected marker genes without the database

<b style="color: blue;">--tree</b>
    Whether build a tree || default: N || Y or N
    Y will generate the tree based on the marker genes using FastTree
    But this will require more time to execute the program
</pre>
