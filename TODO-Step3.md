# Reference Sequence Mapping
Gotta figure out the best way to incorporate refseq mapping. Here are substeps of step 3:

    derep_and_sort(data, sample, preview)
Definitely after dereplication
    cluster(data, sample, preview, noreverse, nthreads)
    build_clusters(data, sample)
    muscle_align(data, sample)
