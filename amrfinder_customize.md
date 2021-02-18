# Overview

`amrfinder_customize` allows the addition of gene sequences and protein point mutations to the AMRFinderPlus database in a fairly consistent way. There are several limitations at this time, so if they impact you please let us know and we can work on fixing them.

You can only add protein genes, either to existing "families" or to new families. They will not be treated as "alleles" in our database which have a special handling where a family symbol is returned if the sequence match is not identical. 

Right now we only have protein point mutations that can be added, either to existing genes for an existing "`--organism`" or 

# Testing 
make test_customdb

# Adding proteins
This requires two files. One a FASTA file, and a tab-delimited metadata file that provides information about each of the genes. See below for formats.

# Adding point mutations

This requires a FASTA file with the wildtype sequence and a tab-delimited metadata file for the point mutations. See below for formats.

### FASTA file

The defline needs to contain two tab-delimited fields. 
1. The sequence accession (or other identifier)
2. The gene symbol

Example: 
```
>aac6p_me_acc   aac(6')-novel
MTNSNDSVTLRLMTEHDLAMLYEWLNRSHIVEWWGGEEARPTLADVQEQYLPSVLAQESVTPYIAMLNGE
PIGYAQSYVALGSGDGWWEEETDPGVRGIDQLLANASQLGKGLGTKLVRALVELLFNDPEVTKIQTDPSP
SNLRAIRCYEKAGFEKQGTVTTPDGPAVYMVQTRQAFERTRSVA
>mexR_acc       mexR
MNYPVNPDLMPALMAVFQHVRTRIQSELDCQRLDLTPPDVHVLKLIDEQRGLNLQDLGRQMCRDKALITRKIRELEGRNLVRRERNPSDQRSFQLFLTDEGLAIHQHAEAIMSRVHDELFAPLTPVEQATLVHLLDQCLAAQPLEDI*
```

### Gene metadata file

This is a tab-delimited file describing each of the genes you want to add to the AMRFinderPlus database with the following fields. Each gene symbol must have an entry in this file to be identified.  must have an entry in the metadata file:
1. `gene_symbol` - The symbol that will be printed in the Gene symbol field of the AMRFinderPlus results
2. `reportable`  - This determines the "Scope" of the added gene. `1` for "Plus" genes and `2` for "Core"
3. `type` - text that will go in the `type` field of the AMRFinderPlus report for this gene
4. `subtype` - text that will go in the `subtype` field of the AMRFinderPlus report for this gene
5. `class` - text that will go in the `class` field of the AMRFinderPlus report for this gene
6. `subclass` - text that will go in the `subclass` field of the AMRFinderPlus report for this gene
7. `protein_name` - text that will go in the `Sequence name` field of the AMRFinderPlus report for this gene

A header line is optional. Here is an example:
```
#gene_symbol	reportable	type	subtype	class	subclass	protein_name
aac(6')-novel   2       AMR     AMR     AMINOGLYCOSIDE  AMINOGLYCOSIDE  Aminoglycoside modifying enzyme AAC(6')-novel
```

### Point mutation metadata file

This is a tab-delimited file describing each of the point mutations you want to add to the AMRFinderPlus database. Each 