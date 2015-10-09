## Alternative ideas for parallelization. 

- multiprocessing is not working perfectly right now
- it would be nice to have MPI functionality

#### Ways of parallelizing
_pyrad_ was somewhat naively parallelized by running each sample on a separate processor, but ideally there are better ways to do this in _ipyrad_. Steps 1,2,5 can be parallelized by breaking large files into chunks, which I have implemented in s1 and s2 so far. Step3 has to be run on each sample separately, and each sample can only efficiently use about 4-6 processors before there are limiting returns from vsearch. So multiple samples should be run at once, but optimizing this can be a little tricky. Steps 6-7 are easy to parallelize. 


#### Problem in Multiprocessing (currently implemented)
[issue discussed here](https://github.com/ipython/ipython/issues/6109)  
It seems the fix is to upgrade to pyzmq==14.5.0.  (I need to test this still).

I seem to keep getting stalled processes somewhat randomly while running in a Jupyter notebook. As in, it will stall sometimes and other times not when I run the exact same code. I'm not sure if this is a problem of calling Multiprocessing and having it also interact with ZeroMQ methods used by IPython, my guess is that it has to do with not killing processes properly, or rather, with IPython trying to execute the next line of code in a cell before allowing full time to kill the process. Is that crazy? It doesn't seem to happen when I execute only a single `step` function in a cell. Maybe a super short sleep function would fix this... but that seems pretty hacky. We either need to fix this or find an alternative parallel method. Fixing would probably be easiest, but other methods that allow for MPI would be an improvement...

#### IPython.parallel (ipyparallel)
While this seems really cool and new reading through the documentation makes it sounds quite complicated to incorporate into the code in a way that would still allow us to run ipyrad in the old command-line method without having to call ipcluster before running the code. But I haven't researched this too intensively yet. 

