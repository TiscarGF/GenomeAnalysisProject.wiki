# Genome Analysis report of Paper I by Zhang et al 2017

## Reads quality control with FASTQC software:
- What is the structure of a FASTQ file?
A FASTQ file normally uses four lines per sequence in which line 1 begins with a '@' character and is followed by a sequence identifier and an optional description (like a FASTA title line). Line 2 is the raw sequence. Line 3 begins with a '+' character and is optionally followed by the same sequence identifier (and any description) again. Finally, Line 4 encodes the quality values for the sequence in Line 2, and must contain the same number of symbols as letters in the sequence.

- How is the quality of the data stored in the FASTQ files? How are paired reads identified? The data is stored using different graph that give you different information about the quality of the reads. For a single-read run, one Read 1 (R1) FASTQ file is created for each sample per flow cell lane. For a paired-end run, one R1 and one Read 2 (R2) FASTQ file is created for each sample for each lane.

- How is the quality of your data? 
Good, before the trimming was good-regular for read1 and regular for read2 and after trimming both paired-reads had good quality.

- What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses? 

## Reads preprocessing with Trimmomatic software:
- How many reads have been discarded after trimming?
Input Read Pairs: 1666667 
Both Surviving: 1666280 (99.98%) 
Forward Only Surviving: 387 (0.02%) 
Reverse Only Surviving: 0 (0.00%) 
Dropped: 0 (0.00%)

- How can this affect your future analyses and results?
This can affect a lot as we are at the beginning of the analysis, and whatever happens here it will be magnified through the whole analysis. 

- How is the quality of your data after trimming?
Much better. For the paired-trimmed-reads1 the quality of all bases are in the green upper part of the graph and for read2 is the same although the quality is in general a bit lower (see results and powerpoint).
  
- What do the LEADING, TRAILING and SLIDINGWINDOW options do?
 These commands are doing: 1) LEADING: Remove all bases with a base quality lower than 3 beginning from the 5' end; 2) TRAILING: Remove all bases with a base quality lower than 3 beginning from the 3' end; and 3) SLIDINGWINDOW means that if the average quality of 4 bases side-by-side falls below 15 trimm the read.

## Genome Assembly with Canu software:
- What information can you get from the plots and reports given by the assembler (if you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
- What is the difference between a ‘contig’ and a ‘unitig’?
A unitig is a special kind of contig. Wherever a contig end intersects the middle of another contig, the contig is split in unitigs. A contig is therefore, a contiguous length of genomic sequence in which the order of bases is known to a high confidence level.
- What is the difference between a ‘contig’ and a ‘scaffold’?
A contig is a contiguous length of genomic sequence in which the order of bases is known to a high confidence level. While the scaffold is a portion of the genome sequence reconstructed from end-sequenced whole-genome shotgun clones which means that scaffolds are composed of contigs and gaps. 
- What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?
- Some assemblers can include a read-correction step before doing the assembly. What is this step doing?
- How different do different assemblers perform for the same data?

## Assembly evaluation with Quast software:
- What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)?
- How does your assembly compare with the reference assembly? What can have caused the differences?
- Why do you think your assembly is better/worse than the public one?
When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?

## Genome annotation with Prokka software:
- What types of features are detected by the software? Which ones are more reliable a priori?
- How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
- Why is it more difficult to do the functional annotation in eukaryotic genomes?
- How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?
- How can you evaluate the quality of the obtained functional annotation?
- How comparable are the results obtained from two different structural annotation softwares?

## Homology search with Blastn:
- How relevant is the output format that you choose?
- How do the resulting hits vary when you change the minimum e-value?
- How is the alignment score calculated?
- How important is the number of threads when you blast against a database, or against a particular sequence?

## Mapping analysis with BWA software:
- What percentage of your reads map back to your contigs? Why do you think that is?
- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?
- What percentage of reads map to genes?
- How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?
- What do you interpret from your read coverage differences across the genome?
- Do you see big differences between replicates?

## Post-mapping analysis with SAMtools:
- What is the structure of a SAM file, and how does it relate to a BAM file?
- What is the structure of vcf and bcf files?
- How many SNPs and INDELs do you get?
- How is the quality of those variants?
- What is the difference between the variant quality, the mapping quality and the fastq quality?
- How are these variantes distributed along the genome?

## Read counting with HTSeq:
- What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?

## Expression analyses with DESeq2 R library:
- If your expression results differ from those in the published article, why could it be?
- How do the different samples and replicates cluster together?
- What effect and implications has the p-value selection in the expression results?
- What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?
- Do you need a normalization step? What would you normalize against? Does DESeq do it?
- What would you do to increase the statistical power of your expression analysis?






