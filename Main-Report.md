# Genome Analysis report: an overview
## Background and purpose:
The paper by Zhang et al.(2017) "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant _Enterococcus faecium (E.faecium)_ during growth in human serum" has the purpose of identifying genes involved in bloodstream growth in this species. What is interesting of this species (and strain) is that is part of the gut microbiome of animals naturally but it can be an opportunistic pathogen. The strain in this article, moreover, it is not present in healthy people and it is only present colonising or in infections of hospitalised immunosuppressed people. This strain has acquired vancomycin resistance and therapy is challenging. Therefore, studying why this happens is interesting to know which genes are involved to identify possible therapeutical targets for this strain.
They compare the gene expression of _E.faecium_ E745  growing in medium (which is used as a control to know what is the expression of genes when growing in a rich media) and growing in human serum (which will allow to know which genes are special for growing in this environment). Genes with differential expression are probably the ones playing a role and allowing for growth in blood, and therefore, the ones that are worth investigating. 

### Differential expression analysis
Differential expression analysis allows to perform statistical analysis to see quantitative changes in expression levels between two groups using normalised read count data. For doing this expression analysis they use RNA-sequencing data and Transposon-sequencing data

Note: Transposons are mobile genetic elements that can be inserted in the genome. In the transposon-sequencing data the incorporation of a transposon in a gene truncates the coding sequence in the gene and these genes are not functional (function off). 

### Assumptions:
In this project, we try to imitate what they did to study this problem but I have only worked with the RNA-sed data (not the Tn-seq data). It is fair to assume that this analysis may lead to similar results and conclusions because we have been provided with the article raw data. The results may not be the same as software and versions of it might be different, including parameters and settings, and I could expect some variation because of these facts.


## Main steps:
The main steps include sequencing and analysing the genome of this strain. The sequenced genome is used to know what genes are present in this strain and which function they have when comparing to a reference genome. _E.faecium_ E745 belongs to clade A-1, which carry genetic elements contributing to pathogeneicity that lead to nosocomial infections of immunocompromised patients. RNA-sequencing data are used to study which genes are expressed (transcribed) in different conditions and to match the transcripts with their respective genes. That step allows to know which genes are differentially expressed depending on the conditions where the bacteria is growing and help to define which ones are involved in serum growth. This comparison between conditions and identifying genes which are more or less transcribed in the strain when growing in serum vs growing in a rich medium will help to assess whether or not they have a role that allows for growth in blood. 

### Data provided and used:
The article provides three different types of sequencing data: 1)Illumina HiSeq 100bp paired-end sequencing; 2)long-read sequencing using PacBio RS II SMRT technology; and 3)Nanopore MinION sequencing. Using different types of data has better performance in assembly statistics and increase the average contig length and number of large contigs. For preprocessing reads, I have used both the Illumina DNA reads (FastQC for quality control and Trimmomatic software for trimming) and PacBio DNA reads (Canu software), while the rest of the analysis have been performed using the assembled genome from PacBio DNA reads assembled with Canu and the RNA-sequencing data(the latter obtained using Illumina HiSeq 2500).


## Specific steps
### Preprocessing
**Quality control of the raw and trimmed reads**
Check the quality control of the raw reads and after the trimming. I have used the following softwares: FastQC (Illumina reads) and Canu (PacBio reads).
Note: Canu software does the Quality control, trimming and assembly.

**Trimming**
Read trimming is the first operation in a sequencing data analysis. It modifies the raw read sequences produced by a sequencer. It is important to know that the changes made to the raw reads may impact all the subsequent steps in the analysis. Read trimming tools remove adapter sequences and bases with low sequencing quality in order to help aligners to achieve a better read mapping result. This step was done using Trimmomatic software for Illumina reads and it was integrated inside the Canu software for PacBio reads.

### Genome assembly and evaluation.
**DNA assembly**
This step links multiple DNA reads in the correct order and position ('assemble').

**Assembly evaluation**
This step assesses the assembly to see if there is correct and if there are gaps or errors.
Assembly validation:
Article: Corrected PacBio reads were assembled using the Celera assembler (v8.1) and assembled contigs were then corrected by aligning Illumina reads using BWA (v0.7.9a) with default parameters for index creation and the BWA-MEM algorithm with the –M optionfor the alignment. SAMtools were used to identify assembly errors (BCFtools are part of SAMtools). Assembly validation could be also done using Quast (produces comparisons of assemblies) or MUMmerplot (script utility that takes output from mummer, nucmer , promer or show-tiling , and converts it to a format suitable for plotting with gnuplot).

### Genome annotation,synteny and visualization
Genome annotation:
Identification and labelling of all relevant features on a genome sequence. The assembled genome was annotated using Prokka.

Aligner: Mapping sequences against a large reference genome.
Differential expression: Comparison between normalised read count data and experimental group(s) read count data to perform statistical analysis with the aim to discover quantitative changes in expression levels between groups.

They find that genes found to be important for pathogenicity in humans were manY_2 and pyrK_2 because when they are affected by transposon insertion (thus, attenuated in vivo) the strains are less virulent than the parental strain in a zebrafish infection model.

## Conclusions
The genes identified can be used as target for novel antibiotics or therapeutic targets to treat multi-drug resistant infections of _E.faecium_ E745. These genes which are involved in nucleotide biosynthesis and carbohydrate metabolism are critical metabolic genes allowing for growth and survival in blood.

