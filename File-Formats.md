![alt text](https://github.com/xinyi15/ChIP-seq-Data-Analysis-Work-Flows/blob/master/figures/pic_02.png)
## Summary

* FASTQ: FASTA with quality
* SAM: Sequence alignment/ Map format
* BAM: Binary sequence alignment/ Map format
* BED: Basic genome interval( 0-based coordinates)
* BW: Tab-limited format to represent values, usually associated with a set of genome coordinates( 0-based coordinates)


## FASTQ
1.  typical file extension: .fastq, .fq; often gzipped (–> .fastq.gz)
2. FASTQ file contains raw read information – 4 lines per read:
   * read ID
   * base calls
   * additional information or empty line
   * sequencing quality measures - 1 per base call

Example:
```
@read001                                                            # read ID
GATTTGGGGTTCAAAGCAGTATCGATCAAATAGTAAATCCATTTGTTCAACTCACAGTTT        # read sequence
+                                                                   # usually empty line
!''*((((***+))%%%++)(%%%%).1***-+*''))**55CCF>>>>>>CCCCCCC65        # ASCII-encoded quality scores
```
## SAM
1. typical file extension: .sam
2. SAM file contains a short header section (entries are marked by @ signs) and an alignment section where each line corresponds to a single read (thus, there can be millions of these lines)

Example:
```
Header section
@HD    VN:1.3    SO:coordinate
@SQ    SN:conticA    LN:443
@SQ    SN:contigB    LN:1493
@SQ    SN:contigC    LN:328

Tab-delimited read alignment information lines
1:497:R:-272+13M17D24M	113	1	497	37	37M	15	100338662	0	CGGGTCTGACCTGAGGAGAACTGTGCTCCGCCTTCAG	0;==-==9;>>>>>=>>>>>>>>>>>=>>>>>>>>>>	XT:A:U	NM:i:0	SM:i:37	AM:i:0	X0:i:1	X1:i:0	XM:i:0	XO:i:0	XG:i:0	MD:Z:37
```

|Col	|Field |Type   |Brief description                      | Example |
| ----- |:----:| -----:|--------------------------------------:|----------:|
|1	|QNAME|String|	Read Name| 1:497:R:-272+13M17D24M
|2	|FLAG|	Int|	SAM flag --> decode| 113
|3	|RNAME|	String|	References sequence NAME/contig name or * for unmapped| 1
|4	|POS|	Int|	mapped position of base 1 of a read on the reference sequence| 497
|5	|MAPQ|	Int|	MAPQ mapping quality| 37
|6	|CIGAR|	String|	CIGAR string describing insertions and deletions| 37M
|7	|RNEXT|	String|	Ref. name of the mate/next read| 15
|8	|PNEXT|	Int|	Position of the mate/next read| 100338662
|9	|TLEN|	Int|	Template length| 0
|10	|SEQ|	String|	Read Sequence| CGGGTCTGACCTGAGGAGAACTGTGCTCCGCCTTCAG
|11	|QUAL|	String|	Read Quality| 0;==-==9;>>>>>=>>>>>>>>>>>=>>>>>>>>>>
|12	|TAGS|	String|	Additional information in TAG:TYPE:VALUE format|XT:A:U	NM:i:0	SM:i:37	AM:i:0	X0:i:1	X1:i:0	XM:i:0	XO:i:0	XG:i:0	MD:Z:37

## BAM
1. typical file extension: .bam
2. BAM file contains information about sequenced reads (typically) after alignment to a reference genome
   each line = 1 mapped read, with information about:
   * its mapping quality (how likelihood that the reported alignment is correct)
   * its sequencing quality (the probability that each base is correct)
   * its sequence
   * its location in the genome 
   * etc.

## BW
1. typical file extension: .bw, .bigwig(binary version of a bedGraph or wig file)
2. BW file contains coordinates for an interval and an associated score the score can be anything, e.g. an average read coverage

## BED
1. typical file extension: .bed

 Example:

```
chr1    3204562 3661579 NM_001011874 Xkr4   - #chromosome, start position of the region, end position of the genome
chr1    4481008 4486494 NM_011441    Sox17  -
chr1    4763278 4775807 NM_001177658 Mrpl15 -
chr1    4797973 4836816 NM_008866    Lypla1 +
```

## d. Others
References: 
1. Summary: https://deeptools.readthedocs.io/en/develop/content/help_glossary.html
2. SAM: https://genome.sph.umich.edu/wiki/SAM
3. SAM: http://samtools.github.io/hts-specs/SAMv1.pdf
4. https://github.com/hbctraining/Intro-to-rnaseq-hpc-O2/blob/master/lectures/NGS_workflows.pdf
