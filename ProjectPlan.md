**Data management plan scheme:**
***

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