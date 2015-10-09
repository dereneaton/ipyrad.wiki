# Install
* Ensure binaries get copied to the python library bin directory, my setup.py didn't do it right.

# Config
* Ensure the binary paths are set properly, perhaps with assert(). If binary paths are bad it fails silently in weird ways.


### Recommended
My thought is that we recommend only installing ipyrad using pip or (preferably) conda, so that we can ensure that the proper version of IPython, pandas, etc. is installed with it. For now I have been using `pip install -e .` to install _ipyrad_ in development mode with my conda packages. 