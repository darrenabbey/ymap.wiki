This install guide is for branch "ymap2_octave".
===============================================
This document is in process, and will include many changes in installation that are not documented here now.
-------------------------------------------------------------------------------------------------------------

These dependencies should all be available from your linux repository:
* Apache 2.4.52: Install with PHP module.
* PHP 8.1.2: Install PHP-GD module is required for image processing.
* [Python](https://www.python.org/downloads/) 3.5.2: YMAP has been migrated to Python 3.
* [Octave](https://octave.org/) : Octave packages "io", "matgeom", "statistics", and "image" must be installed using the -global flag.
> Depending on the version of Octave installed from your repo, you may have to install older versions of the packages, such as:<br>
octave:1> pkg install -global "https://sourceforge.net/projects/octave/files/Octave%20Forge%20Packages/Individual%20Package%20Releases/io-2.7.1.tar.gz"<br>
octave:2> pkg install -global "https://sourceforge.net/projects/octave/files/Octave%20Forge%20Packages/Individual%20Package%20Releases/statistics-1.4.3.tar.gz"<br>
octave:3> pkg install -global "https://sourceforge.net/projects/octave/files/Octave%20Forge%20Packages/Individual%20Package%20Releases/matgeom-1.2.4.tar.gz"<br>
(This version of the matgeom package will throw a warning due to an unused script not being found. This can be ignored for YMAP.)
octave:1> pkg install -global "https://sourceforge.net/projects/octave/files/Octave%20Forge%20Packages/Individual%20Package%20Releases/io-2.7.1.tar.gz"<br>


octave:3> pkg install -global "https://sourceforge.net/projects/octave/files/Octave%20Forge%20Packages/Individual%20Package%20Releases/image-2.18.1.tar.gz"<br>




* [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) 2.4.4: Used to align sequence reads to reference genome.
* [samtools](http://samtools.sourceforge.net/) 1.13: Used for various SAM/BAM file handling steps.
* [seqtk](https://github.com/lh3/seqtk) 1.3-r106: Used to downsample overly large sequence datasets.
* [pigz](): A parallel implementation of gz.
* [zip]():
* [timg](): Used for image preview in command-line admin interface.


This dependency isn't in the standard repository:
* [wigToBigWig](https://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/): Used for generating reference genome figures.
>  Install into YMAP root directory using 'wget https://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/wigToBigWig' or similar.


***
For a multi-user environment, assign at least one account as admin by placing empty files "**admin.txt**" and "**super.txt**" in the user directory. This account will have additional tabs in the user interface, for approving new account registration and watching for failed jobs that may require code updates.

***

YMAP should work on any *nix environment. It may work on Windows, though it was not tested. The biggest problem seems to be samtools (which are not cross platform), but that perhaps can be [solved with Cygwin](http://azaleasays.com/2014/09/29/install-samtools-in-cygwin/).

1. If you're installing YMAP on a local server you will need to install and set up Apache. Run Apache with the basic configuration to make sure it works with [http://localhost/](http://localhost/). (On Mac, steps 1-3 are documented [here](http://jason.pureconcepts.net/2014/11/install-apache-php-mysql-mac-os-x-yosemite/) for Yosemite and [here](http://jason.pureconcepts.net/2012/10/install-apache-php-mysql-mac-os-x/) for previous versions.)
2. Set up the [PHP](https://www.php.net/) plugin for Apache. Test it with (for example) the phpinfo() call.
3. In php.ini, set the [date.timezone](http://php.net/manual/en/datetime.configuration.php#ini.date.timezone), otherwise there will be a lot of junk errors regarding it in Apache’s error log.
4. Install the other dependencies. Note that later you will need to reference them in the scripts (see the following point), so you may want to install them into a single directory (especially if you don't have root on the machine). Versions may or may not be important - I have not been able to test all versions that you might find available. These are the versions I am currently using.
5. Copy [local_installed_programs_template.sh](../) to active copy named [local_installed_programs.sh](../) and update to point to the above software.
6. Run the installe_YMAP command in the YMAP commandline tool ("bash YMAPcli.sh install_YMAP"). This sets up the YMAP daemon that manages the data processing queue and it localizes a few settings files.
7. Create ".pepper.php" in the YMAP root directory to include the following, then fill in the double-quotes with a long string of random characters to add complexity to password hashes. It is a security risk to skip this step, leading to password hashes that can easily be cracked. **Do not change this string after initially setting up your YMAP install! Make a backup of this file. If this file is lost or corrupted, you will be unable to access user accounts via the YMAP user interface.** The accounts will remain accessible via the commandline interface.
> \<\?php $pepper = ""; \?\>

8. Browse to [http://localhost/index.php](http://localhost/index.php) (or where ever you chose to install) to use YMAP.
9. Submit a new user request via the user interface.
10. Via command-line, unlock your new user account by deleting the "locked.txt" file in the user directory ([YMAP root]/users/[name]/)
11. Via command-line, activate your new user account by creating an empty "active.txt" file in the user directory.
12. Via command-line, convert your user account to an admin account by creating an empty file called "admin.txt" in the user directory. This account will be needed to confirm or reject later new user account requests.
13. Via command-line, convert your user account to a super admin account by creating an empty file called "super.txt" in the user directory. This account will be needed to review project status from other users.
14. Install a [reference genome](https://www.candidagenome.org/download/sequence/C_albicans_SC5314/Assembly21/current/C_albicans_SC5314_A21_current_chromosomes.fasta.gz) using the "Reference Genomes" tab of the user interface.
> 1. YMAP currently doesn't support diploid assemblies.
> 2. Deselect the mtDNA from the chromosomes to process. Usually, this element is too small to be usefully presented in the standard figures.