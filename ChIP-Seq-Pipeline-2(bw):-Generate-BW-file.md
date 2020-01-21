## a. Connect to Longleaf 
1. Change your current directory to Your /pine directory.
```
cd /pine/scr/<o>/<n>/<onyen> (the “o/n/” are the first two letters of your ONYEN)
```
2. Load packages

```
module load bowtie2
module load samtools
module load deeptools
```
3. Set downloaded fstq file name as f

```
eg:  f=SRR5385276
```
## b. Covert BAM file into BW file
1. Align reads to the genome with Bowtie2

    After downloading a BAM file, we can generate a file that can be looked at in a genome browser.

* Note:

     - -x: /path/to/genome_indices_directory

     - -U: /path/to/FASTQ_file 

     - -S: /path/to/output/SAM_file 
```
bamCoverage -b <Input>/${f}.sam.filtered.sam.bam.sorted.bam.nodup.bam \
-o <Output>/${f}.bw \
--binSize 20 \
--normalizeUsing BPM \
--smoothLength 60 \
--extendReads 150 \
--centerReads \
-p 6 2> <Output>/${f}.log
```

## c. Others
References: 
1. Longleaf: https://its.unc.edu/research-computing/longleaf-cluster/

Additional Code:

1. Pipeline 2: https://github.com/xinyi15/ChIP-seq-Data-Analysis-Work-Flows/blob/master/scr/ChIP_seq_pipeline_2(bw).sh