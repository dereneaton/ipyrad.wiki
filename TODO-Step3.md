# Reference Sequence Mapping
Gotta figure out the best way to incorporate refseq mapping. Definitely after dereplication, and probably before clustering. Also, how to deal with return data from mapping. How to return both the successfully mapped reads in an intelligible way (can we preserve location information? That could be useful downstream), and also to return unmapped reads for de novo.

## Test reference sequence file
* Do we generate this somehow or use a fragment from some other assembly? I'm going to test with a moderate sized zebra finch chromosome with hard masked repeats. Might want to think about what to actually do with low-complexity/repetitive regions.

Try:
* Filter reads
