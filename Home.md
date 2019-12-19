# NCBI Antimicrobial Resistance Gene Finder Plus (AMRFinderPlus)

See [[Version 1 documentation|v1 Home]] for the most recent non-development
release. We will continue to support version 1 until AMRFinderPlus has been
more thoroughly tested and is ready for full release.

## Overview for AMRFinderPlus 3.4.7

This software and the accompanying database are designed to find acquired
antimicrobial resistance genes in bacterial protein or assembled nucleotide
sequences as well as known point mutations for several taxa. With AMRFinderPlus
we have added select members of additional classes of genes such as virulence
factors, biocide, heat, acid, and metal resistance genes.

By default the results returned by AMRFinderPlus will be
similar to those returned by AMRFinder with some additional data on function.
See [[Running AMRFinderPlus]] for information on how to get the additional hit types.

### New in version 3.4.7  (AMRFinderPlus)

- Database format and ftp directory changed from version 3.2.3 to allow the
detection of small indels and to add headers to some database files. *NOTE*:
This release is not backwards compatible with the AMRFinderPlus v1.0 - v3.2
databases. See [[AMRFinderPlus database]]. 
- This version contains some minor bug fixes, some improvements in error
reporting, and we have replaced the --gpipe option with a --pgap option
that will properly interpret the output of the PGAP pipeline
(https://github.com/ncbi/pgap). A --gpipe_org option has been added for use in
the NCBI Pathogen Detection pipeline.

See [[New in AMRFinderPlus]] for more information.

## Installation

AMRFinder requires BLAST and HMMER. We provide instructions using BioConda to
install the prerequisites.

[[Installation Instructions|Installing-AMRFinder]]

## Methods

AMRFinder can be run in multiple modes with protein sequence as input and/or
with DNA sequence as input. To get maximum information it should be run with
both protein and nucleotide. When run with protein sequence it uses both BLASTP
and HMMER to search protein sequences for AMR genes along with a hierarchical
tree of gene families to classify and name novel sequences. With nucleotide
sequences it uses BLASTX translated searches and the hierarchical tree of gene
families. Adding the `--organism` option enables screening for point mutations
in select organisms and suppresses the reporting of some that are extremely
common in those organisms.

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

## amrfinder-announce mailing list

[Subscribe to the amrfinder-announce mailing list](http://www.ncbi.nlm.nih.gov/mailman/listinfo/amrfinder-announce) to get updates when we release new versions of
the software or database. This is a low-traffic list.

## Help

Note that this version of AMRFinderPlus is an alpha version. If you have any
questions about or experience problems running AMRFinderPlus, please contact
pd-help@ncbi.nlm.nih.gov.

[[License / Public Domain Notice|Licenses]]

## Publication

See our our [AMRFinder paper](https://www.ncbi.nlm.nih.gov/pubmed/31427293) for more details.

### Citation

Feldgarden, M., Brover, V., Haft, D.H., Prasad, A.B., Slotta, D.J., Tolstoy, I., Tyson, G.H., Zhao, S., Hsu, C.-H., McDermott, P.F., Tadesse, D.A., Morales, C., Simmons, M., Tillman, G., Wasilenko, J., Folster, J.P., Klimke, W., 2019. Validating the NCBI AMRFinder Tool and Resistance Gene Database Using Antimicrobial Resistance Genotype-Phenotype Correlations in a Collection of NARMS Isolates. Antimicrob. Agents Chemother. 63 no. 11 (November 1, 2019): e00483-19 https://doi.org/10.1128/AAC.00483-19.

