## Alternative ideas for parallelization. 

- multiprocessing is not working perfectly right now
- it would be nice to have MPI functionality

#### Multiprocessing (currently implemented)
I seem to keep getting stalled processes somewhat randomly while running in a Jupyter notebook. As in, it will stall sometimes and other times not when I run the exact same code. I'm not sure if this is a problem of calling Multiprocessing and having it also interact with ZeroMQ methods used by IPython, my guess is that it has to do with not killing processes properly, or rather, with IPython trying to execute the next line of code in a cell before allowing full time to kill the process. Is that crazy? We either need to fix this or find an alternative parallel method. Fixing would probably be easiest, but other methods that allow for MPI would be an improvement...

#### IPython.parallel (ipyparallel)
While this seems really cool and new reading through the documentation makes it sounds quite complicated to incorporate into the code in a way that would still allow us to run ipyrad in the old command-line method without having to call ipcluster before running the code. But I haven't researched this too intensively yet. 

