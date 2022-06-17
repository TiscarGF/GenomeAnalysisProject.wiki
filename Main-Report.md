# Genome Analysis report: an overview
## Background and purpose:
The paper by Zhang et al.(2017) "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant _Enterococcus faecium (E.faecium)_ during growth in human serum" has the purpose of identifying genes involved in bloodstream growth in this species. What is interesting of this species (and strain) is that is part of the gut microbiome of animals naturally but it can be an opportunistic pathogen. Moreover, _E.faecium_ E745 belongs to clade A-1, which carry genetic elements contributing to pathogeneicity that lead to nosocomial infections of immunocompromised patients. The strain in this article, moreover, it is not present in healthy people and it is only present colonising or infecting hospitalised immunosuppressed people. This strain has acquired vancomycin resistance and therapy is challenging. Therefore, studying why this happens is interesting to know which genes are involved to identify possible therapeutical targets for this strain.
They compare the gene expression of _E.faecium_ E745  growing in medium (which is used as a control to know what is the expression of genes when growing in a rich media) and growing in human serum (which will allow to know which genes are special for growing in this environment). Genes with differential expression are probably the ones playing a role and allowing for growth in blood, and therefore, the ones that are worth investigating. 

### Differential expression analysis
Differential expression analysis allows to perform statistical analysis to see quantitative changes in expression levels between two groups using normalised read count data. For doing this expression analysis they use RNA-sequencing data and Transposon-sequencing data

Note: Transposons are mobile genetic elements that can be inserted in the genome. In the transposon-sequencing data the incorporation of a transposon in a gene truncates the coding sequence in the gene and these genes are not functional (function off). 

### Assumptions
In this project, we try to imitate what they did to study this problem but I have only worked with the RNA-sed data (not the Tn-seq data). It is fair to assume that this analysis may lead to similar results and conclusions because we have been provided with the article raw data. The results may not be the same as software and versions of it might be different, including parameters and settings, and I could expect some variation because of these facts.


## Main steps:
The main steps include sequencing and analysing the genome of this strain. The sequenced genome is used to know what genes are present in this strain and which function they have when comparing to a reference genome. RNA-sequencing data are used to study which genes are expressed (transcribed) in different conditions and to match the transcripts with their respective genes. That step allows to know which genes are differentially expressed depending on the conditions where the bacteria is growing and help to define which ones are involved in serum growth. This comparison between conditions and identifying genes which are more or less transcribed in the strain when growing in serum vs growing in a rich medium will help to assess whether or not they have a role that allows for growth in blood. 

### Data provided and used
The article provides three different types of DNA sequencing data: 1)Illumina HiSeq 100bp paired-end sequencing; 2)long-read sequencing using PacBio RS II SMRT technology; and 3)Nanopore MinION sequencing. Apart they provide RNA-seq and Tn-seq data sequenced by Illumina HiSeq. For preprocessing reads, I have used both the Illumina DNA reads (FastQC for quality control and Trimmomatic software for trimming) and PacBio DNA reads (Canu software), while the rest of the analysis have been performed using the assembled genome from PacBio DNA reads assembled with Canu and the RNA-sequencing data(the latter obtained using Illumina HiSeq 2500).


## Specific steps and results of each
### Preprocessing
**Quality control of the raw and trimmed reads**
Check the quality control of the raw reads and after the trimming. I have used the following softwares: FastQC (Illumina reads) and Canu (PacBio reads).
Note: Canu software does the Quality control, trimming and assembly.

**Trimming**
Read trimming is the first operation in a sequencing data analysis. It modifies the raw read sequences produced by a sequencer. It is important to know that the changes made to the raw reads may impact all the subsequent steps in the analysis. Read trimming tools remove adapter sequences and bases with low sequencing quality in order to help aligners to achieve a better read mapping result. This step was done using Trimmomatic software for Illumina reads and it was integrated inside the Canu software for PacBio reads.

Both Illumina DNA reads had good quality before and after the trimming. The quality improved after trimming.

### Genome assembly and evaluation
**DNA assembly**
This step links multiple DNA reads in the correct order and position ('assemble'): Canu software.

**Assembly evaluation**
This step assesses the assembly to see quality or major errors to correct or that may lead to not having the correct assembled genome. This step was done using Quast and the report ended up in a good evaluation (see powerpoint for graphs).

***Results***
I obtained 9 contigs using PacBio reads for the genome assembly of this strain. However, in the article they obtained 15 contigs but, although they also used the PacBio reads for the genome assembly, they corrected the assembly with Illumina HiSeq 100 bp paired-end reads and refined them with MinION 2D reads. So, the different ways can be an explanation why the number of contigs differ. Moreover, they used the Celera assembler (that is not longer maintained) and I used Canu (that is a fork of the Celera assembler and the one that is recommended now for assembling genomes using PacBio reads).

### Genome annotation, synteny and visualization
**Genome annotation**
Identification and labelling of all relevant features on the assembled genome sequence. The assembled genome was annotated using Prokka.

**Synteny** 
The order of the genetic elements was checked using Blast comparing the annotated genome and the reference genome. 

**Visualization** 
It was done using artemis comparison tool (ACT). The red and blue bands represent the forward and reverse matches, respectively. 

***Results*** Compared to the referece genome of the species, I could see that our strain E745 strain has two (reverse matches in blue) inverted a big areas of the genome, one smaller and another one much bigger (in the visualization it corresponded to the areas painted like a blue sand clock). Moreover, there were many red lines that corresponded to (forward matches) elements that are oriented in the same way although some of them are located in different areas of the genome and it can be assumed that are mobile elements or elements that have been moved within the genome.
About the annotation, in the article the full annotation was publicly available in NCBI Genbank under accession CP014529 and it showed 3093 protein coding sequences. In my annotation, I obtained 3130 coding sequences. As we used the reference genome for annotation, it could be that new coding sequences have been annotated since the strain E745 was annotated in this article and, now, when I have done the annotation, it can find more coding sequences. Moreover, in the article they using the Prokka version 1.10 while now I have used the Prokka version 1.45.

### Mapping, read count and differential expression
Note: Use of three replicates per condition.

**Mapping**
Aligning RNA read sequences against the assembled genome using BWA and SAMtools.

**Read count**
Read counts were done using Htseq using as input the mapped reads and the annotated genome, which ended up in a txt file with the counts.

**Differential expression**
Comparison between normalised read count data and experimental groups (in my case I compared BHI vs serum). I used DESeq2 R library to do the statistical analysis with the aim to discover quantitative changes in expression levels between groups (see picture in presentation). I selected the 6 genes that had the most significant Log2ChangeFold. In my case the comparison was between BHI and serum and I got that those six genes had negative values in BHI compared to serum (meaning that they are much more expressed in serum).

### Final visualization
Artemis and the Prokka annotated genome were used to visualize the 6 genes that were contributing to serum growth. Among these six genes, three of them were well anotated and they were identified as: **purC, purL and purQ**. Those genes are inside a cluster of genes involved in purine and pyrimidine biosynthesis (see presentation).

## Conclusions
The genes identified from the RNA-seq data (purC,purL and purQ) can be used as a target for novel antibiotics or therapeutic targets to treat multi-drug resistant infections of _E.faecium_ E745. These genes are involved in nucleotide biosynthesis allowing for growth and survival in blood. Moreover, similar results and conclusions were obtained by the original authors.

