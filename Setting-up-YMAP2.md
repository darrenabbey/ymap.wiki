This install guide is for branch "ymap2_octave".
===============================================
This document is in process, and will include many changes in installation that are not documented here now.
-------------------------------------------------------------------------------------------------------------

Dependencies:
* [tiv] (https://github.com/stefanhaustein/TerminalImageViewer) for image preview in commandline admin interface.<br>
* [Fadso] (https://github.com/hkuwahara/sleaping) for FASTQ subsampling to have more predictable memory utilization.
* [pigz] (parallel implementation of gz) should be available from your Linux repository.
* [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) 2.4.4:
* [samtools](http://samtools.sourceforge.net/) 1.13:
* [Python](https://www.python.org/downloads/) 3.5.2: Python 2 is no longer officially supported, so Ymap has been migrated to Python 3.
* [Octave](https://octave.org/) : Octave packages "matgeom" and "statistics" must be installed.


***
For a multi-user environment, assign at least one account as admin by placing an empty file "**super.txt**" in the user directory. This account will have an additional tab in the user interface, for approving new account registration.

***

Ymap should work on any *nix environment. It may work on Windows, though it was not tested. The biggest problem seems to be samtools (which are not cross platform), but that perhaps can be [solved with Cygwin](http://azaleasays.com/2014/09/29/install-samtools-in-cygwin/).

1. Install and set up Apache. Run Apache with the basic configuration to make sure it works with [http://localhost/](http://localhost/). (On Mac, steps 1-3 are documented [here](http://jason.pureconcepts.net/2014/11/install-apache-php-mysql-mac-os-x-yosemite/) for Yosemite and [here](http://jason.pureconcepts.net/2012/10/install-apache-php-mysql-mac-os-x/) for previous versions.) I am currently using Apache 2.4.52 (Ubuntu) on a Linux Mint machine.
2. Set up the [PHP](https://www.php.net/) plugin for Apache. Test it with (for example) the phpinfo() call.
> 1. PHP 8.1.2 is currently tested version for use in Ymap.
> 2. Install PHP-GD module for image processing.
3. In httpd.conf set the DocumentRoot and Directory settings to point to Ymap’s directory.
4. In php.ini, set the [date.timezone](http://php.net/manual/en/datetime.configuration.php#ini.date.timezone), otherwise there will be a lot of junk errors regarding it in Apache’s error log.
5. In Ymap’s directory, create the following directories: ‘users’, 'logs', 'queue'.
> 1. Run "chmod go+w " if needed to make the directories writable by Apache.
6. Install the following software. Note that later you will need to reference them in the scripts (see the following point), so you may want to install them into a single directory (especially if you don't have root on the machine). Versions may or may not be important - I have not been able to test all versions that you might find available. These are the versions I am currently using.
> 1. [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) 2.4.4: 
> 2. [samtools](http://samtools.sourceforge.net) 1.13: 
> 3. [Python](https://www.python.org/downloads/) 3.5.2: Python 2 is no longer officially supported, so Ymap has been migrated to Python 3.
> 4. [Octave](https://octave.org/) : I no longer have access to Matlab, so the actively maintained branch is now "ymap_octave". **Octave packages "matgeom" and "statistics" must be installed.**
7. Copy [local_installed_programs_template.sh](../) to active copy named [local_installed_programs.sh](../) and update to point to the above software.
8. Run the installe_YMAP command in the YMAP commandline tool ("bash YMAPcl.sh install_YMAP"). This sets up the YMAP daemon that manages the data processing queue and it localizes a few settings files.
9. Create ".pepper.php" in the ymap root directory to include the following, then fill in the double-quotes with a long string of random characters to add complexity to password hashes. It is a security risk to skip this step, leading to password hashes that can easily be cracked. **Do not change this string after initially setting up your YMAP install! Make a backup of this file. If this file is lost or corrupted, you will be unable to access user accounts via the YMAP user interface.**
> \<\?php $pepper = ""; \?\>

10. Browse to [http://localhost/index.php](http://localhost/index.php) (or where ever you chose to install) to use Ymap.
11. Submit a new user request via the user interface.
12. Via command-line, unlock your new user account by deleting the "locked.txt" file in the user directory (http://Ymap/users/[name]/)
13. Via command-line, activate your new user account by creating an empty "active.txt" file in the user directory.
14. Via command-line, convert your user account to an admin account by creating an empty file called "admin.txt" in the user directory. This account will be needed to confirm or reject later new user account requests.
15. Via command-line, convert your user account to a super admin account by creating an empty file called "super.txt" in the user directory. This account will be needed to review projects from other users.
16. Install a [reference genome](https://www.candidagenome.org/download/sequence/C_albicans_SC5314/Assembly21/current/C_albicans_SC5314_A21_current_chromosomes.fasta.gz) using the "Reference Genomes" tab of the user interface.
> 1. YMAP currently doesn't support diploid assemblies.
> 2. Deselect the mtDNA from the chromosomes to process. Usually, this element is too small to be usefully presented in the standard figures.