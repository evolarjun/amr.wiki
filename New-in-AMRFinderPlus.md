# AMRFinderPlus 4.0

__WARNING:__ This version has a different database format from versions 1.0-3.12 and is not compatible with those database versions (Database releases 2018-03-30.1 to 2024-07-22.1). Run `amrfinder -u` after installing to download the most recent compatible database version.


Version 4.0 includes [StxTyper](https://github.com/ncbi/stxtyper/) to accurately type stx operons. We hope to have a manuscript describing this soon.

Because this version includes other software the [source installation process](Compile-from-source) has changed slightly.

A few other changes have been made:

- Filenames have been changed for some of the database files to standardize file extensions. Basically `.fa` extensions have been added to FASTA files and extensions have been chnaged to `.tsv` for the tab-delimited files. See [[AMRFinderPlus database#file-formats]] for more information.
- The optional `hierarchy_node` field will now contain two node IDs for fusion proteins and stx operons separated by '::'
- The ability to have different curated blast cutoffs at multiple levels of the hierarchy with the same reference protein has been added
- Output field names have changed as below to make them more uniform across our outputs including MicroBIGG-E:

 | Field  | New name |
 | ------ | -------- |
 | Protein identifier  | Protein id |
 | Contig id  | Contig id |
 | Start  |   |
 | Stop  |   |
 | Strand  |   |
 | Gene symbol  | Element symbol |
 | Sequence name  | Element name |
 | Scope  |   |
 | Element type  | Type |
 | Element subtype  | Subtype |
 | Class  |   |
 | Subclass  |   |
 | Method  |   |
 | Target length  |   |
 | Reference sequence length  |   |
 | % Coverage of reference sequence  | % Coverage of reference |
 | % Identity to reference sequence  | % Identity to reference |
 | Alignment length  |   |
 | Accession of closest sequence  | Closest reference accession |
 | Name of closest sequence  | Closest reference name |
 | HMM id  | HMM accession |
 | HMM description  |   |
 | Hierarchy node  |   |


Please open a GitHub issue or email us at pd-help@ncbi.nlm.nih.gov if you any questions or concerns.

