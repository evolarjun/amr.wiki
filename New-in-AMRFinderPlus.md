# AMRFinderPlus 3.8

**WARNING:** This version has a different database format from versions 1.0-3.7, and is not compatible with those database versions (Database releases 2018-03-30.1 to 2020-03-20.1). Run `amrfinder -u` after installing to download the most recent compatible database version.

## New features

The format of the database has changed to add headers to some files and enable the detection of small indel mutations. 

The current database files are [[described here|AMRFinderPlus database]].

This version contains some minor bug fixes, some improvements in error reporting, and we have replaced the --gpipe option with a --pgap option that will properly interpret the output of the PGAP pipeline (https://github.com/ncbi/pgap). A --gpipe_org option has been added for internal use. 

## Upgrading

See [[Upgrading]] for instructions on how to update to the latest version of the software and database.

See [[Installing AMRFinder]] for help with new installations.

## Known issues

* The association between GFF lines and FASTA entries is fragile. AMRFinderPlus works with NCBI produced GFF and protein files, but possibly not others. See the --pgap option to use AMRFinderPlus with annotation files created with [PGAP](https://github.com/ncbi/pgap/wiki)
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
    # AMR genes, plus genes, protein and nucleotide point mutations, skip blacklisted genes and combine results
    amrfinder -p <protein.fa> -g <protein.gff> -n <assembly.fa> -O Campylobacter 

# Help

Please email us at pd-help@ncbi.nlm.nih.gov if you any questions or concerns.

