
This code is still in development! It might not run perfectly first time. If you do have any problems, you can
* log an issue with the GitHub issue tracker.

There are a few bugs that have come up multiple times. Here is a short list of them:
* Getting confused between a cell and a string.
    The 'mutation' field is currently stored as a string, but has been changed from a string within a cell. This can cause problems with referencing the CFTR mutation name.