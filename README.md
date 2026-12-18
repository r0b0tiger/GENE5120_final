# GENE5120_final
Section A is meant to be done on bash. This code downloads the FASTQ files and the indexed reference genome file. It also decompresses the reference genome.
Section B is meant to be done on bash. This code creates a SAM file from the FASTQ files and indexed reference genome.
Section C is meant to be done on bash. This code creates a sorted BAM file from the SAM file. The BAM file is used to create a compressed VCF file. The VCF file is decompressed and used to create a .txt file which stores only the data lines of the VCF file.
Section D is meant to be done on python. This code creates a data frame from the .txt file which presents every variant identified within the VCF file. The following columns are represented in the data frame: chromosome, position, ID, reference
sequence, alternative sequence, quality score, filter, site-level information, and sample-
level format.
Section E is meant to be done on python. This code creates a data frame of the variants which have a quality score at or above the 20th percentile.
Section F is meant to be done on python. This code creates a data frame of the variants found on chromosomes 1 through 9.
Section G is meant to be done on python. This code creates a data frame of the average quality scores for every chromosome. It uses this data frame to create a bar chart displaying this information.
