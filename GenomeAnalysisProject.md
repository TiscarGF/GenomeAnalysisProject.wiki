Welcome to the GenomeAnalysisProject wiki of Tiscar Graells!

**Article:** Zhang, X., de Maat, V., Guzmán Prieto, A.M. et al. RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. BMC Genomics 18, 893 (2017). https://doi.org/10.1186/s12864-017-4299-9

**Q&A about the paper:**

•	Very briefly, what is the purpose of the study?
The purpose of the study was to identify genes involved in bloodstream growth in _E.faecium._

•	What would be the main steps you need to take?
The main steps are to sequence and analyse the genome of the strain to identify which genes are present. Identify which genes are more transcribed or less transcribed in the strain when growing in serum vs growing in a rich medium to assess whether or not they have a role that allows for growth in blood. Investigate what happens if those identified genes related to growth in blood are not functional and what happens with virulence and fitness costs.

•	Why did the authors want to assemble this species, why is it interesting?
The authors wanted to assemble this species because it is part of the gut microbiome of animals naturally but it can be an opportunistic pathogen. The strain in the article, moreover, it is not present in healthy people and it is only present colonising or in infections of hospitalised immunosuppressed people.

•	What different kinds of sequencing data were used for the genome assembly? Why did they use more than one technique?
They use Illumina HiSeq 100bp paired-end sequencing and long-read sequencing using PacBio RS II SMRT technology and the Nanopore MinION system. Because using both (hybrid assemblies using PacBio long reads and HiSeq contigs) it has been seen that produces improvements in assembly statistics and increase in the average contig length, contig N50 size, and number of large contigs.

•	How did they validate their assembly? Can you think of other ways of doing this?
Corrected PacBio reads were assembled using the Celera assembler (v8.1) and assembled contigs were then corrected by aligning Illumina reads using BWA (v0.7.9a) with default parameters for index creation and the BWA-MEM algorithm with the –M optionfor the alignment. SAMtools were used to identify assembly errors (BCFtools are part of SAMtools). Assembly validation could be also done using Quast (produces comparisons of assemblies) or MUMmerplot (script utility that takes output from mummer, nucmer , promer or show-tiling , and converts it to a format suitable for plotting with gnuplot).

•	How was the genome annotated?
The corrected sequences were annotated using Prokka (v1.10).

•	What is read trimming and why is it useful?
Read trimming is the first operation in a sequencing data analysis pipeline that modifies the read sequences produced by a sequencer. It is important to know that the changes made to the raw reads may impact all the subsequent steps in the analysis pipeline. Read trimming tools remove adapter sequences and bases with low sequencing quality in order to help aligners to achieve a better read mapping result.

•	What is differential expression analysis and how is the genome and RNA sequencing data used?
Differential expression analysis is when you have the normalised read count data and you have an experimental group with read count data for performing statistical analysis to discover quantitative changes in expression levels between groups. The genome is used to know what genes are present in the strain and which function they have and then, the RNA seq data is used to study which genes are expressed (transcribed) in different conditions and to match the transcripts with their respective genes. That allows to know which genes are differentially expressed depending on the conditions analysed.

•	Why do they compare the gene expression of _E. faecium_ growing in human serum versus a rich medium?
Because for identifying these genes you need a control to compare and see what is unique or special when growing in serum. They can identify the differences in gene expression of _E.faecium_ when it is growing in the rich medium vs when it is growing in serum. Those genes upregulated and/or highly expressed when growing in serum compared to the levels when growing in rich medium are probably the ones playing a role and allowing for growth in blood, and therefore, the ones that are worth investigating.

•	What is a transposon and how does its incorporation affect a gene (is the gene function turned on or off)?
A transposon is a mobile genetic element that can be inserted in the genome of organisms. In this case, the incorporation of a transposon in a gene truncates the coding sequence in the gene and these gene is not functional (function off).

•	What genes did they find to be important for pathogenicity in humans, how did they come to this conclusion?
Genes found to be important for pathogenicity in humans were manY_2 and pyrK_2 because when they are affected by transposon insertion (thus, attenuated in vivo) the strains are less virulent than the parental strain in a zebrafish infection model.

•	What do they hope these genes will be used for?
They hope that the genes identified in this study can be used as target for novel antibiotics or anti-infective techniques to treat multi-drug resistant infections of _E.faecium._

•	What were the main results and conclusions of this study?
The main results and conclusions of the study are that genes involved in nucleotide biosynthesis and carbohydrate metabolism are critical metabolic genes allowing for growth and survival of _E.faecium_ in blood, and, therefore probable therapeutic targets.
