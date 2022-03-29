Project I: Zhang, X., de Maat, V., Guzmán Prieto, A.M. et al. RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. BMC Genomics 18, 893 (2017). https://doi.org/10.1186/s12864-017-4299-9

<p>****Aim of the project:****
<p>The aim of the project is to identify genes that contribute to the growth of _Enterococcus faecium_ in blood through transcriptomic profiling when the bacteria grows in serum vs when it grows in rich nutrient medium. The information provided in this analysis can help to identify targets for the development of novel therapies for multidrug resistant _E.faecium_.

***

<p>****Data management plan scheme:****
<p> Folders (and subfolders): </p>
<p>-Documentation
<p>-Code
<p>-Notebooks
<p>-Data
<p>--RawData
<p>--Metadata
<p>-Results
<p>--Figures
<p>--Tables
<p>--Reports
<p>-Scratch

***

**Project plan:**
***
In the following table, there are detailed the steps to realize in this project by order (first one at the top and last step at the bottom), the software used in each step, the input and output data, the approximate time needed for each step and the lab session aimed for every step.

| Step (by order)                             | Software                   | Input                      | Output                     | Time                               | Lab  |
| ------------------------------------------- | -------------------------- | -------------------------- | -------------------------- | ---------------------------------- | ---- |
| Reads quality control                       | FastQC                     | Illumina DNA reads         | Illumina DNA reads         | 15 min                             | 30/3 |
| Reads processing                            | Trimmomatic                | Illumina DNA reads         | Illumina DNA trimmed reads | 50 min                             | 30/3 |
| Reads quality control                       | FastQC                     | Illumina DNA trimmed reads | Illumina DNA trimmed reads | 15 min                             | 30/3 |
| Reads quality control                       | Canu                       | PacBio DNA reads           | PacBio DNA reads           | 4.5 h (time for all Canu analysis) | 8/4  |
| DNA assembly                                | Canu                       | PacBio trimmed DNA reads   | Assembled contigs          | 4.5 h                              | 8/4  |
| Assembly evaluation                         | Quast                      | Fasta sequences            | Assembled genome           | 15 min                             | 19/4 |
| Genome structural and functional annotation | Prokka                     | Assembled genome           | Annotated genome           | 5 min                              | 19/4 |
| Aligner/mapping                             | BWA for single reads       | Assembled genome           | Aligned genome             | 15 min                             | 19/4 |
| Aligner/mapping                             | BWA for paired-end reads   | Assembled genome           | Aligned genome             | 30 min                             | 21/4 |
| Differential expression count               | Htseq for single reads     | RNA seq                    | RNA seq                    | 10 min                             | 21/4 |
| Differential expression count               | Htseq for paired-end reads | RNA seq                    |  RNA seq                   | 2 to 7 h                           | 21/4 |
| Differential expression comparison          | Deseq2                     | RNA seq                    | RNA seq                    | variable                           | 27/4 |
| Visualization                               | IGV                        | Genome                     | Genome visualization       | variable                           | 28/4 |
<p>Project plan for extra work to accomplish extra tasks(if possible for labs 3/5, 11/5, 16/5 and 17/5):<\p>

| Step (by order)                           | Software   | Input                                 | Output                             | Time     |
| ----------------------------------------- | ---------- | ------------------------------------- | ---------------------------------- | -------- |
| DNA assembly with Illumina                | Spades     | Illumina DNA trimmed reads            | Assembled contigs                  | 2 h      |
| Assembly evaluation                       | MUMmerplot | Fasta sequences                       | Assembled genome                   | 5 min    |
| Assembly evaluation and SNPs calling      | BCFtools   | Fasta sequences                       | Assembled genome                   | 90 min   |
| Evaluate antibiotic resistance potential  | ResFinder  | Annotated genes related to resistance | Information about resistance genes | variable |
| Plasmid identification by homology search | Blastn     | Plasmid genome                        | Plasmid genome                     | variable |
| Align/mapping  in Tn seq data             | BWA        | Tn seq data                           |  Tn seq data                       | 30 min   |
