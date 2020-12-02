# Developer Workflow Overview

Developer workflow is fairly straightforward. Make the necessary code changes and simply run `make`, followed by `./pdfgrader`. There shouldn't be any need to run `make install` unless something went wrong in the installation process. 

# Make workflow

The make workflow is fairly straightforward. You should only need to use `make` or `make install`. Occasionally, you might use `make clean-custom`, `make clean-git`, or `make clean-autotools`.

If you need to mess with the Makefile or maybe add a new command, the file you're looking for is probably pdfgrader/program/Makefile.am. This is the Makefile that autotools uses. Here you can also see a full list of dependencies and package names.



