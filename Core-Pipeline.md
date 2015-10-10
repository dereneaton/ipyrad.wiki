Important files generated and specific config used by each step.

## Step 1 - Demultiplex
**In** - Raw reads from 'raw_fastq_path', must be in fastq format 

**Out** - Demultiplexed individuals to \<work\>/fastq/*.gz & info to <work>/stats/s1_demultiplex_stats.txt 

## Step 2 - Filter based on Phred Q score
**Out** - \<work\>/edits/*.fasta

## Step 3 - Cluster reads within individuals
**Out**
* Dereplicated and sorted reads: <work>/edits/*.derep
* \<work\>/clust_\<tolerance\>/
 * *.htemp     - FASTA file of unmatched searches (vsearch) 
 * *.utemp     - user defined output stats from vsearch 
 * *.clust.gz  - unaligned clusters
 * *.clustS.gz - Aligned clusters (post-muscle)

## Step 4

