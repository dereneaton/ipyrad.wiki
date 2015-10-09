## Alternative ideas for parallelization. 

- multiprocessing is not working perfectly right now
- it would be nice to have MPI functionality

#### Multiprocessing (currently implemented)
I seem to keep getting stalled processes somewhat randomly while running in a Jupyter notebook. As in, it will stall sometimes and other times not when I run the exact same code. I'm not sure if this is a problem of calling Multiprocessing and having it also interact with ZeroMQ methods used by IPython, perhaps with not killing processes properly. We either need to fix this or find an alternative parallel method. 

#### IPython.parallel (ipyparallel)
While this seems really cool and new reading through the documentation makes it sounds quite complicated to incorporate into the code in a way that would still allow us to run ipyrad in the old command-line method without having to call ipcluster before running the code. But I haven't researched this too intensively yet. 

