# AMRFinderPlus 3.2.3

**WARNING:** This version has a different database format from versions 3.0 to 3.1, and is not compatible with those database versions. Run `amrfinder -u` after installing to download the most recent compatible database version.

## New features

The database directory on our site has changed from https://ftp.ncbi.nlm.nih.gov/pathogen/Antimicrobial_resistance/AMRFinderPlus/data/ to https://ftp.ncbi.nlm.nih.gov/pathogen/Antimicrobial_resistance/AMRFinderPlus/database/ where we have altered the format to include a database version to better handle any format changes we may need to make in the future.

The current database files are [[described here|AMRFinderPlus database]].

This version contains very minor bug fixes and some changes to functionality when using the `--gpipe` option which is designed for internal (NCBI) pipeline use.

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

