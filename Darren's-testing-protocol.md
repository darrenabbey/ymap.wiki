The various test files described can be downloaded from the “Example Datasets” tab in the user interface. The file links are organized relative to the figure in the paper which they contributed to, so you may have to look a bit to find the specific ones referenced below.

Where "different selections for bias corrections" is specified, the default bias corrections were applied for generating the associated cartoon, but it is also possible to play around with the bias corrections to make sure they work.

Note that some projects have dependencies as follows:

* 4 -> 3
* 7 -> 5 -> 3
* 8 -> 5 -> 3
* 9 -> 7 -> 5 -> 3
* 10 -> 8 -> 5 -> 3
* 12 -> 11
* 13 -> 11
* 14 -> 11
* 15 -> 11
* 14 -> 9 -> 7 -> 5 -> 3
* 15 -> 10 -> 8 -> 5 -> 3

***

# The SnpCghArray module

## Project 1

Dataset Name: **Project-1**  
Description: **test_SnpCghArray_Ss2**  
Ploidy of experiment: **2.0**  
Baseline ploidy: **2.0**  
Generate figure with annotations: **Yes**  
Data type: **SnpCgh microarray**  
[Different selections for bias corrections.]  

Select "Add SnpCgh array data…” button and choose an array dataset.  The specific dataset isn’t important for general testing.

![Project 1 expected output.](https://farm8.staticflickr.com/7282/16583241770_5beb0fbc05_b.jpg)

***

# The WGseq module

## Project 2: Illustrate CNV estimates & SNP density in parental dataset, single-end reads.

Dataset Name: **Project-2**  
Description: **test_WGseq_SC5314-s**  
Ploidy of experiment: **2.0**  
Baseline ploidy: **2.0**  
Generate figure with annotations: **Yes**  
Data type: **Whole Genome NGS**  
Read type: **"single-end reads”**  
Reference genome: **C_albicans_SC5314_vA21-s02-m09-r07**  
Haplotype map: **[none defined]**  
Parental strain: **[This strain is parental type]**  
[Different selections for bias corrections.]  

Load one sequence file when prompted. This file should represent sequencing data from SC5314.

![Project 2 expected output.](https://farm9.staticflickr.com/8613/16582969770_4d5a31a941_b.jpg)

## Project 3: Illustrate CNV estimates & SNP density in parental dataset, paired-end reads.

Dataset Name:  **Project-3**  
Description: **test_WGseq_SC5314-p**  
Ploidy of experiment: **2.0**  
Baseline ploidy: **2.0**  
Generate figure with annotations: **Yes**  
Data type: **Whole Genome NGS**  
Read type: **"paired-end reads”**  
Reference genome: **C_albicans_SC5314_vA21-s02-m09-r07**  
Haplotype map: **[none defined]**  
Parental strain: **[This strain is parental type]**  
[Different selections for bias corrections.]  

Load two sequence files when prompted. These files should represent sequencing data from SC5314.

![Project 3 expected output.](https://farm9.staticflickr.com/8613/16582969770_4d5a31a941_b.jpg)

## Project 4: Illustrate CNV estimates and SNP density in haploid derived from SC5314.

Dataset Name: **Project-4**  
Description: **test_WGseq_12353**  
Ploidy of experiment: **1.0**  
Baseline ploidy: **1.0**  
Generate figure with annotations: **Yes**  
Data type: **Whole Genome NGS**  
Read type: **"paired-end reads”**  
Reference genome: **C_albicans_SC5314_vA21-s02-m09-r07**  
Haplotype map: **[none defined]**  
Parental strain: **[This strain is parental type]**  
[Different selections for bias corrections.]  

Load two sequence files when prompted. These files should represent sequencing data from haploid YJB12353.

![Project 4 expected output.](https://farm8.staticflickr.com/7644/16564698457_f4d3873fd6_b.jpg)

## Project 5: Illustrate CNV estimates and SNP density changes in haploid derived from SC5314.

Dependencies: [Project 3]

Dataset Name: **Project-4**  
Description: **test_WGseq_12353_vs_SC5314**  
Ploidy of experiment: **1.0**  
Baseline ploidy: **1.0**  
Generate figure with annotations: **Yes**  
Data type: **Whole Genome NGS**  
Read type: **"paired-end reads”**  
Reference genome: **C_albicans_SC5314_vA21-s02-m09-r07**  
Haplotype map: **[none defined]**  
Parental strain: **Project-3**  
[Different selections for bias corrections.]  

Load two sequence files when prompted. These files should represent sequencing data from haploid YJB12353.

![Project 5 expected output.](https://farm8.staticflickr.com/7641/16582795148_38afa3442e_b.jpg)

## Project 6: Illustrate CNV estimates and SNP density changes vs hapmap for SC5314.

Dataset Name: **Project-6**  
Description: **test_WGseq_12353_vs_SC5314Hapmap**  
Ploidy of experiment: **1.0**  
Baseline ploidy: **1.0**  
Generate figure with annotations: **Yes**  
Data type: **Whole Genome NGS**  
Read type: **"paired-end reads”**  
Reference genome: **C_albicans_SC5314_vA21-s02-m09-r07**  
Haplotype map: **C_albicans_SC5314_A21-s02-m09-r07**  
[Different selections for bias corrections.]  

Load two sequence files when prompted. These files should represent sequencing data from haploid YJB12353.

![Project 6 expected output.](https://farm8.staticflickr.com/7622/16582795308_481c964b3f_b.jpg)

## Project 7: Generate novel haplotype map 1

Dependencies: [Project 3][Project 5]

Hapmap Name: **Project-7**  
Description: **test_hapmap_1**  
Reference Diploid Genome: **C_albicans_SC5314_vA21-s02-m-09-r07**  
Construct a hapmap from **[one diploid]** strains.  
Parental strain: **Project-3**  
First strain: **Project-5**  

Define chr1 as all ‘a’.  
Define chr2 as all ‘b’  
Define first half (1..1143195) of chrR as ‘a’.  
Define second half (1143196..2286390) of chrR as ‘b’  
Select colors for each homolog in test_hapmap_1. Choose 'green' and 'dark orange' to match example outputs.  

Select **“Finalize haplotype map.”** button once it appears.

## Project 8: Generate novel haplotype map 2.

Dependencies: [Project 3][Project 5]

Hapmap Name: **Project-8**  
Description: **test_hapmap_2**  
Reference Diploid Genome: **C_albicans_SC5314_vA21-s02-m-09-r07**  
Construct a hapmap from **[one diploid]** strains.  
Parental strain: **Project-3**  
First strain: **Project-5**  

Define chr1 as all ‘a’.  
Define chr2 as all ‘b’.  
Define first half (1..1143195) of chrR as ‘a’.  
Define second half (1143196..2286390) of chrR as ‘b’  
Select colors you for each homolog in test_hapmap_2. Choose 'blue' and 'yellow' to match example outputs.  

Select **“Add haplotype entry...”** button once it appears.

Next strain: **Project-5**

Define chr3 as all ‘a’.  
Define chr4 as all ‘b’.  
Define first third (1..396976) of chr5 as ‘a’.  
Define second third (396977..793953) of chr5 as ‘b’.  

Select **“Finalize haplotype map.”** button once it appears.

## Project 9: Test novel haplotype map 1.

Dependencies: [Project 7]

Dataset Name: **Project-9**  
Description: **test_WGseq_12353_vs_hapmap_1**  
Ploidy of experiment: **1.0**  
Baseline ploidy: **1.0**  
Generate figure with annotations: **Yes**  
Data type: **Whole Genome NGS**  
Read type: **"paired-end reads”**  
Reference genome: **C_albicans_SC5314_vA21-s02-m09-r07**  
Haplotype map: **Project-7**  
[Different selections for bias corrections.]  

Load two sequence files when prompted. These files should represent sequencing data from haploid YJB12353.

![Project 9 expected output.](https://farm8.staticflickr.com/7607/16791930661_657bf3d860_b.jpg)

## Project 10: Test novel haplotype map 2.

Dependencies: [Project 8]

Dataset Name: **Project-10**  
Description: **test_WGseq_12353_vs_hapmap_2**  
Ploidy of experiment: **1.0**  
Baseline ploidy: **1.0**  
Generate figure with annotations: **Yes**  
Data type: **Whole Genome NGS**  
Read type: **"single-end reads”**  
Reference genome: **C_albicans_SC5314_vA21-s02-m09-r07**  
Haplotype map: **Project-8**  
[Different selections for bias corrections.]  

Load one sequence file when prompted. This file should represent sequencing data from haploid YJB12353.

![Project 10 expected output.](https://farm8.staticflickr.com/7646/16585775007_6538fab96a_b.jpg)

***

# The ddRADseq module

## Project 11: setup reference dataset for normalization.

Dataset Name: **Project-11**  
Description: **test_ddRADseq_SC5314**  
Ploidy of experiment: **2.0**  
Baseline ploidy: **2.0**  
Generate figure with annotations: **Yes**  
Data type: **ddRADseq**  
Read type: **TXT file**  
Reference genome: **C_albicans_SC5314_vA21-s02-m09-r07**  
Haplotype map: **[none defined]**  
Parental strain: **[This strain is parental type]**  
[Different selections for bias corrections.]  

Load ddRADseq TXT formatted data file for reference strain SC5314.

![Project 11 expected output.](https://farm8.staticflickr.com/7282/16563093517_230747bbe7_b.jpg)

## Project 12: examine corrected CNV estimates and LOH vs parent dataset.

Dependencies: [Project 11]

Dataset Name: **Project-12**  
Description: **test_ddRADseq_11461_vs_SC5314**  
Ploidy of experiment: **2.0**  
Baseline ploidy: **2.0**  
Generate figure with annotations: **Yes**  
Data type: **ddRADseq**  
Read type: **TXT file**  
Reference genome: **C_albicans_SC5314_vA21-s02-m09-r07**  
Haplotype map: **[none defined]**  
Parental strain: **Project-11**  
[Different selections for bias corrections.]  

Load ddRADseq TXT formatted data file for strain YJB11461.

![Project 12 expected output.](https://farm9.staticflickr.com/8612/16769209171_d9e1638c6b_b.jpg)

## Project 13: examine corrected CNV estimates and LOH vs SC5314 haplotype map.

Dependencies: [Project 11]

Dataset Name: **Project-13**  
Description: **test_ddRADseq_11461_vs_SC5314_and_hapmap**  
Ploidy of experiment: **2.0**  
Baseline ploidy: **2.0**  
Generate figure with annotations: **Yes**  
Data type: **ddRADseq**  
Read type: **TXT file**  
Reference genome: **C_albicans_SC5314_vA21-s02-m09-r07**  
Haplotype map: **C_albicans_SC5314_A21-s02-m09-r07**  
Parental strain: **Project-11**  
[Different selections for bias corrections.]

Load ddRADseq TXT formatted data file for strain YJB11461.

![Project 13 expected output.](https://farm9.staticflickr.com/8752/16771568011_d8d2866599_b.jpg)

## Project 14: examine corrected CNV estimates and LOH vs. novel haplotype map 1.

Dependencies: [Project 7][Project 11]

Dataset Name: **Project-14**  
Description: **test_ddRADseq_11461_vs_SC5314_and_novelHapmap-1**  
Ploidy of experiment: **2.0**  
Baseline ploidy: **2.0**  
Generate figure with annotations: **Yes**  
Data type: **ddRADseq**  
Read type: **TXT file**  
Reference genome: **C_albicans_SC5314_vA21-s02-m09-r0**7  
Haplotype map: **Project-7**  
Parental strain: **Project-11**  
[Different selections for bias corrections.]  

Load ddRADseq TXT formatted data file for strain YJB11461.

![Project 14 expected output.](https://farm8.staticflickr.com/7623/16606920919_7e244e49e6_b.jpg)

## Project 15: examine corrected CNV estimates and LOH vs. novel haplotype map 2.

Dependencies: [Project 8][Project 11]

Dataset Name: **Project-15**  
Description: **test_ddRADseq_11461_vs_SC5314_and_novelHapmap-2**  
Ploidy of experiment: **2.0**  
Baseline ploidy: **2.0**  
Generate figure with annotations: **Yes**  
Data type: **ddRADseq**  
Read type: **TXT file**  
Reference genome: **C_albicans_SC5314_vA21-s02-m09-r07**  
Haplotype map: **Project-8**  
Parental strain: **Project-11**  
[Different selections for bias corrections.]  

Load ddRADseq TXT formatted data file for strain YJB11461.

![Project 15 expected output.](https://farm8.staticflickr.com/7621/16603665540_2291410db4_b.jpg)

## Project 16: Check user-interface visualization of projects.

Dependencies: Any one user-installed project **and** any one system-installed project.

Confirm that both projects are displayed in the lower active-area and that both appear to have buttons available for all the different sub-figures associated with the project.

## Project 17: Install novel genome.

Dependencies: none.

Install FASTA file for novel genome using the "Reference Genomes" tab in the user interface.
The FASTA file can be raw with any of the several commonly used extensions, or it can be compressed into a .ZIP or .GZ archive.
First select the FASTA file to upload. Once the upload is done, click the "Finalize" button to setup some basic information about the genome. When this is done, the genome will begin processing.

## Project 18: Install WGseq data associated with novel genome.

Dependencies: [Project 17].

Find a sequence dataset appropriate to the novel genome you've just installed. Make a new project in the user interface, select your new genome, and upload the data for processing.