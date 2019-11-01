# AMRFinderPlus 3.2.1

**WARNING:** This version has a new database format and is not compatible with previous database versions. Run `amrfinder -u` after installing to download the most recent compatible database version.

## New features

This version has a new database format and is not compatible with previous database versions. 

The database directory on our site has changed from https://ftp.ncbi.nlm.nih.gov/pathogen/Antimicrobial_resistance/AMRFinderPlus/data/ to https://ftp.ncbi.nlm.nih.gov/pathogen/Antimicrobial_resistance/AMRFinderPlus/database/ where we have altered the format to include a database version to better handle any format changes we may need to make in the future.

The current database files are described [[Here|AMRFinderPlus database]].

This version contains some bug fixes, addresses github issues #10 and #14, and has renamed the --O/--organism option from Vibrio to Vibrio_cholerae because the blacklisted genes from Vibrio_cholerae are not common in other Vibrio species and so should be reported there.

## Upgrading

See [[Upgrading]] for instructions on how to update to the latest version of the software and database.

See [[Installing AMRFinder]] for help with new installations.

## Known issues

* The association between GFF lines and FASTA entries is fragile. AMRFinderPlus works with NCBI produced GFF and protein files, but possibly not others. 
* Customers installing from the binary distribution have sometimes had linking problems because of glibc versions and libcurl. Please let us know if you have problems. Bioconda installations should avoid these issues.

# Usage: 

    # print a list of command-line options
    amrfinder --help 

    # Download the latest AMRFinderPlus database
    amrfinder -u
    
    # Protein AMRFinderPlus
    amrfinder -p <protein.fa> 

    # Translated nucleotide AMRFinderPlus
    amrfinder -n <assembly.fa>

    # protein AMRFinderPlus using GFF to get genomic coordinates
    amrfinder -p <protein.fa> -g <protein.gff> 

    # search for AMR genes and Campylobacter protein mutations
    amrfinder -p <protein.fa> -O Campylobacter 

    # Search for everything AMRFinderPlus can find:
    # AMR genes, plus genes, protein and nucleotide point mutations and combine results
    amrfinder -p <protein.fa> -O Campylobacter -g <protein.gff> -n <assembly.fa> 

# Help

    Please email us at pd-help@ncbi.nlm.nih.gov if you any questions or concerns.

