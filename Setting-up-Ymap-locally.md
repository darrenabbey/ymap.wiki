Create a "**.pepper.php**" file in the YMAP root directory with a new one-time random string: **\<\?php $pepper = "[one-time random string]"; \?\>**

For a multi-user environment, assign at least one account as admin by placing an empty file "**super.txt**" in the user directory. This account will have an additional tab in the user interface, for approving new account registration.

***

Ymap should work on any *nix environment. It may work on Windows, though it was not tested. The biggest problem seems to be samtools (which are not cross platform), but that perhaps can be [solved with Cygwin](http://azaleasays.com/2014/09/29/install-samtools-in-cygwin/).

1. Install and set up Apache. Run Apache with the basic configuration to make sure it works with [http://localhost/](http://localhost/). (On Mac, steps 1-3 are documented [here](http://jason.pureconcepts.net/2014/11/install-apache-php-mysql-mac-os-x-yosemite/) for Yosemite and [here](http://jason.pureconcepts.net/2012/10/install-apache-php-mysql-mac-os-x/) for previous versions.) I am currently using Apache 2.4.52 (Ubuntu) on a Linux Mint machine.
2. Set up the [PHP](https://www.php.net/) plugin for Apache. Test it with (for example) the phpinfo() call.
> 1. PHP 8.1.2 is currently tested version for use in Ymap.
> 2. Install PHP-GD module for image processing.
3. In httpd.conf set the DocumentRoot and Directory settings to point to Ymap’s directory.
4. In php.ini, set the [date.timezone](http://php.net/manual/en/datetime.configuration.php#ini.date.timezone), otherwise there will be a lot of junk errors regarding it in Apache’s error log.
5. In Ymap’s directory, create a ‘users’ directory and a 'logs' directory:
> 1. Run "chmod go+w " if needed to make the directories writable by Apache.
6. Install the following software. Note that later you will need to reference them in the scripts (see the following point), so you may want to install them into a single directory (especially if you don't have root on the machine). Versions may or may not be important - I have not been able to test all versions that you might find available.
> 1. [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) 2.1.0: 
> 2. [samtools](http://samtools.sourceforge.net) 1.13: 
> 3. [OpenJDK](https://www.openlogic.com/openjdk-downloads) 8: Version of JDK from Oracle will likely also work, but I have not tested currently.
> 4. [Picard tools](http://broadinstitute.github.io/picard/index.html) : I'm currently running version 1.105. The oldest version available from Broad Institute is currently 1.120, which seems to be working for others.
> 5. [Seqtk](https://github.com/lh3/seqtk): Run ‘make’ in the source code directory.
> 6. [Python](https://www.python.org/downloads/) 3.5.2: Python 2 is no longer officially supported, so Ymap has been migrated to Python 3.
> 7. [Numpy](http://www.numpy.org) 1.8.0:
> 8. [PyPy](http://pypy.org) 2.5: Optional, if you want to use it make sure to set $python_exec in local_installed_programs.sh accordingly.
> > 9. [Abra2](https://github.com/mozack/abra2) 2.24: [abra2-2.24.jar] is current most up-to-date version. This jar file is missing a file [libAbra.so]. The missing file can be found in [abra2-2.23.jar] file. **(Abra2 is no longer actively used in YMAP.)**
> 10. [Matlab](http://matlab.com) : The version I have access to is 2014b, newer versions are likely to work. **(Octave, a matlab-compatible open source project, is reported to work well but I have not tested it.)**
7. Copy [local_installed_programs_template.sh](../) to active copy named [local_installed_programs.sh](../) and update to point to the above software.
8. Copy [config_template.sh](../) to active copy named [config.sh](../) and update contents as desired.
9. Create ".pepper.php" in the ymap root directory to include the following, then fill in the double-quotes with a long string of random characters to add complexity to password hashes. It is a security risk to skip this step, leading to password hashes that can easily be cracked. **Do not change this string after initially setting up your YMAP install!**
> <?php $pepper = ""; ?>
10. Browse to [http://localhost/index.php](http://localhost/index.php) (or where ever you chose to install) to use Ymap.
11. Submit a new user request via the user interface.
12. Via command-line, unlock your new user account by deleting the "locked.txt" file in the user directory (http://Ymap/users/[name]/)
13. Via command-line, activate your new user account by creating an empty "active.txt" file in the user directory.
14. Via command-line, convert your user account to an admin account by creating an empty file called "admin.txt" in the user directory. This account will be needed to confirm or reject later new user account requests.
15. Via command-line, convert your user account to an admin account by creating an empty file called "super.txt" in the user directory. This account will be needed to review projects from other users.
16. Install a [reference genome](http://www.candidagenome.org/download/sequence/C_albicans_SC5314/Assembly21/current/C_albicans_SC5314_version_A21-s02-m09-r08_chromosomes.fasta.gz) using the "Reference Genomes" tab of the user interface.
> 1. Reference genomes should have the chromosomes marked (the linked file is Assembly 21 with the chromosomes marked). We currently don't support Assemblies that come with hapmaps, so Assembly 22 won't work.
> 2. Deselect the mtDNA from the chromosomes to process, otherwise it will cause errors down the line.