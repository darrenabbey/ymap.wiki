This is a configuration file used by many scripts in Ymap to run 3rd party programs. It is generally a good idea to not hardcode any 3rd party executables into scripts, because they may not exist in Apache's environment, or because they may be of a wrong version (in a multi-user environment).

This file must be named `local_installed_programs.sh` and should be put in Ymap's root. It should be readable and executable by Apache's user. It should not be version-controlled (although its template may be), to prevent pull headaches in the different environments we're running.

Below is a sample for the file:

	#!/bin/bash

	userProgramsLocation="/Users/bermanlab/dev/ymap-software/";

	bowtie2Directory=$userProgramsLocation"bowtie2-2.1.0/";
	java7Directory="/Library/Java/JavaVirtualMachines/jdk1.7.0_71.jdk/Contents/Home/jre/bin/";
	picardDirectory=$userProgramsLocation"picard-1.105/dist/";
	seqtkDirectory="/Users/bermanlab/dev/seqtk/";

	samtools_exec="/usr/local/bin/samtools"
	matlab_exec="/Applications/MATLAB_R2014b.app/bin/matlab"

	# Can be used to run PyPy (or any other Python implementation) instead of
	# CPython for scripts that support it:
	python_exec="/usr/local/bin/pypy"

Explanations for the variables:

* `userProgramsLocation` - for convenience, it's best to install the local software into one directory.
* `[foo]Directory` - the directory in which the relevant binaries exist.
* `[foo]_exec` - paths to the executables themselves.

There is currently a convention on ending directory variables with a slash. This is an historical convention, and of course depends on the usage of these variables by Ymap scripts.