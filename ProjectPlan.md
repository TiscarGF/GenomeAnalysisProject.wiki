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
In the following table, there are detailed the steps to realize in this project by order (first one at the top and last step at the bottom), the software used in each step, the input and output data and the approximate time needed for each step.

| Step (by order)         | Software                   | Input             | Output            | Time     |
| ----------------------- | -------------------------- | ----------------- | ----------------- | -------- |
| Reads processing        | Trimmomatic                | All reads         | Trimmed reads     | 50 min   |
| DNA assembly            | Canu                       | Trimmed reads     | Assembled contigs | 4.5 h    |
| DNA assembly            | Spades                     | Trimmed reads     | Assembled contigs | 2 h      |
| Assembly evaluation     | Quast                      | Assembled contigs | Assembled genome  | 15 min   |
| Assembly evaluation     | MUMmerplot                 | Assembled contigs | Assembled genome  | 5 min    |
| Assembly evaluation     | BCFtools                   | Assembled contigs | Assembled genome  | 90 min   |
| Genome annotation       | Prokka                     | Assembled genome  | Annotated genome  | 5 min    |
| Aligner                 | BWA for single reads       | Assembled genome  | Aligned genome    | 15 min   |
| Aligner                 | BWA for paired-end reads   | Assembled genome  | Aligned genome    | 30 min   |
| Differential expression | Htseq for single reads     | RNA seq reads     | RNA seq           | 10 min   |
| Differential expression | Htseq for paired-end reads | RNA seq reads     |  RNA seq          | 2 to 7 h |
