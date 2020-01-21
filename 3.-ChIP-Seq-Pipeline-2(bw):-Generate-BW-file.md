We can convert an alignment of reads or fragments(BAM file) into a coverage track (bigWig). The coverage is calculated as the number of reads per bin, where bins are short consecutive counting windows of a defined size. It is possible to extended the length of the reads to better reflect the actual fragment length.

## a. Connect to Longleaf 
1. Change your current directory to Your /pine directory.
```
cd /pine/scr/<o>/<n>/<onyen> (the “o/n/” are the first two letters of your ONYEN)
```
2. Load packages(The bash code is here: [code file]( https://github.com/xinyi15/ChIP-seq-Data-Analysis-Work-Flows/blob/master/scr/ChIP_seq_pipeline_2(bw).sh))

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

     - -binSize: Size of the bins

     - -smoothLength: The smooth length defines a window, larger than the binSize, to average the number of reads.

     - -normalizeUsing: Use the entered methods to normalize the number of reads per bin. BPM = Bins Per Million mapped reads.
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