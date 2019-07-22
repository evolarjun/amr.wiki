# NCBI Antimicrobial Resistance Gene Finder Plus (AMRFinderPlus)

See [[Version 1 documentation|v1 Home]] for the most recent non-development release. We will continue to support version 1 until AMRFinderPlus has been more thoroughly tested and is ready for full release.

## Overview for AMRFinderPlus 3.0-*alpha*

This software and the accompanying database are designed to find acquired
antimicrobial resistance genes in bacterial protein or assembled nucleotide sequences as 
well as known point mutations for several taxa.
With AMRFinderPlus we have added select members of additional classes of genes such as 
virulence factors, biocide, heat, acid, and metal resistance genes.

### New in version 3.0-*alpha*  (AMRFinderPlus)

**NOTE** This is *alpha* software still under active development. Once
AMRFinderPlus is available as a full release, it will supercede the original
version of AMRFinder. By default the results returned by AMRFinderPlus will be
similar to those returned by AMRFinder with some additional data on function.
See [[Running AMRFinderPlus]] for information on how to get the additional hit types.

See [[AMRFinderPlus 3.0-alpha|AMRFinder-3.0-alpha]] for details

- Screening for point mutations in Salmonella, E. coli and Camplyobacter
- New "plus" genes of interest requested by our collaborators
    - virulence factors
    - biocide resistance
    - metal resistance
    - heat resistance
- Combined and integrated results from nucleotide and protein searches
- New Class and Subclass fields for estimated AMR phenotypes where known
- Updated algorithm also handles curated blast-similarity-based rules for some genes where HMMs have not been developed

## Installation

AMRFinder requires BLAST and HMMER. We provide instructions using BioConda to install the prerequisites.

[[Installation Instructions|Installing-AMRFinder]]

## Methods

AMRFinder can be run in multiple modes with protein sequence as input and/or
with DNA sequence as input. To get maximum information it should be run with
both protein and nucleotide. When run with protein sequence it uses both BLASTP
and HMMER to search protein sequences for AMR genes along with a hierarchical
tree of gene families to classify and name novel sequences. With nucleotide
sequences it uses BLASTX translated searches and the hierarchical tree of gene
families. Adding the `--organism` option enables screening for point mutations
in select organisms.

[[Running AMRFinderPlus]]<br>
[[Methods|Methods]]<br>
[[AMRFinderPlus database]]<br>
[[Interpreting results]]

## Related Resources

The Pathogen Detection team at NCBI has curated other [AMR
Resources](https://www.ncbi.nlm.nih.gov/pathogens/antimicrobial-resistance/resources/)
we encourage you to check out. Most notably the data used by AMRFinder in
a table form with additional metadata is available in the [Reference Gene
Catalog](https://www.ncbi.nlm.nih.gov/pathogens/isolates#/refgene/) and as
a tab-delimited file [Reference Gene Catalog on FTP](https://ftp.ncbi.nlm.nih.gov/pathogen/Antimicrobial_resistance/Data/latest).

## Help

[Subscribe to the amrfinder-announce mailing list](http://www.ncbi.nlm.nih.gov/mailman/listinfo/amrfinder-announce) to get updates when we release new versions of
the software or database. This is a low-traffic list.

Note that this version of AMRFinderPlus is an alpha version. If you have any questions about or experience problems running AMRFinderPlus, please contact pd-help@ncbi.nlm.nih.gov.

[[Licenses]]

## Publication

See our our [paper at bioRxiv](https://www.biorxiv.org/content/10.1101/550707v1) for more details.

### Citation

Feldgarden, Michael, Vyacheslav Brover, Daniel H. Haft, Arjun B. Prasad, Douglas J. Slotta, Igor Tolstoy, Gregory H. Tyson, et al. “Using the NCBI AMRFinder Tool to Determine Antimicrobial Resistance Genotype-Phenotype Correlations Within a Collection of NARMS Isolates.” BioRxiv, February 15, 2019, 550707. https://doi.org/10.1101/550707.
