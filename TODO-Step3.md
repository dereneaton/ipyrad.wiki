# Reference Sequence Mapping
Requirements: Obviously the aligner in this case `smalt`. Also need access to samtools to pull out the mapped and unmapped reads. Can either do this by requiring pysam, or pulling in the samtools binary, I can't figure out which strategy is least distasteful.

Gotta figure out the best way to incorporate refseq mapping. Definitely after dereplication, and probably before clustering. Also, how to deal with return data from mapping. How to return both the successfully mapped reads in an intelligible way (can we preserve location information? That could be useful downstream), and also to return unmapped reads for de novo.

## Test reference sequence file
* Do we generate this somehow or use a fragment from some other assembly? I'm going to test with a moderate sized zebra finch chromosome with hard masked repeats. Might want to think about what to actually do with low-complexity/repetitive regions.

This is how it works:
* Filter reads (demultiplex and rawedit)
* Enter step3
 * Take raw fastq
* smalt map -n <numthreads> -o <output> <input>
* convert to bam: samtools view -b wat.sam > wat.bam
* sort bam: samtools sort -T wat -O bam <input> > <same_input>
* index bam: samtools index <input> #by default creates a <input.idx> file
* write out fastq file: samtools bam2fq wat.bam > wat.fq
 * This returns each file

Currently this writes out all the sequences read in. It should be possible to filter only those reads that map, as well as unmapped reads. It should also be desirable to output some location information, right now it only outputs sample name in the fq.

Todo: test with real fastq input.

## NB
* Smalt `-a` flag will output explicit alignments and indicate deviation from reference. This could be useful.
It outputs a mangled .sam file with positional information like this:

        QUERY:         77 AATTGATACAAATATTCC 94

        REFERENCE:  181717161 AATTGATACAAATATTCC 181717178
.sam file it writes is not parseable by samtools though.


## Thoughts on organization/objects
* The reference_sequence_path should be moved up in the params file ordering. I'm thinking it could be param 5. But maybe we should wait on reordering until after refseq branch is merged. 
* Step3 could have an assembly_method toggle with three options: de_novo (default), reference, and hybrid (if we make a hybrid approach). Indexing only needs to be done for the second two approaches. 
* Step3 reference assembly could create a new dir/ called reference, e.g. data1.dirs.reference
* I suppose the index is a property of the Assembly object, but not of Sample objects... we could make the reference files available as an attribute of the Assembly object, e.g., data1.


 Since .smi and .sma files are created during step3 these could be put