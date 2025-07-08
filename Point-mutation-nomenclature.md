Point mutation nomenclature
=============================

Point mutation nomenclature for AMRFinderPlus is as follows. The basic format is:

    <gene_symbol>_<reference><position><mutation>

- `<gene_symbol>` - Gene symbol for the reference "wildtype" protein (e.g., parC, 23S)

- `<reference>` - This is the reference sequence that is replaced. Usually it will be a single amino-acid or nucleotide, but for deletions it may be multiple amino-acids.

- `<position>` - The position in the reference of the reference sequence relative to the start of the gene. Promoter mutations will have a negative number e.g., [mtrR_G-131A](https://www.ncbi.nlm.nih.gov/pathogens/refgene/#allele:mtrR_G-131A). Note that these positions are designed to match the literature, and as you might imagine from the above promoter mutation the position won't necessarily be an offset from the start of the reference sequence used by AMRFinderPlus. 

- `<mutation>` - This varies depending on the type of mutation and is sometimes composed of multiple parts
   - An amino acid or nucleotide sequence as inbb [gyrA_S83I](https://www.ncbi.nlm.nih.gov/pathogens/refgene/#allele:gyrA_S83I).
   - For a nonsense mutation, the string STOP for a stop codon as in [mgrB_Q30STOP](https://www.ncbi.nlm.nih.gov/pathogens/refgene/#allele:mgrB_Q30STOP).
   - Frame shifts in protein-coding genes are reported with the format fsTer<number> where <number> is the number of amino-acids until the stop codon, e.g., [cirA_Y253CfsTer5](https://www.ncbi.nlm.nih.gov/pathogens/refgene/#allele:cirA_Y253CfsTer5).
   - Deletions will have a "del" for the replacement e.g., [pmrB_ALNQLV129del](https://www.ncbi.nlm.nih.gov/pathogens/refgene/#allele:pmrB_ALNQLV129del).

See the Reference Gene Catalog for a complete [list of curated point mutations](https://www.ncbi.nlm.nih.gov/pathogens/refgene/#subtype:POINT). <!-- The new POINT_DISRUPT model will also identify point mutations in genes that are known to influence resistance when their function is disrupted by mutation; those gene symbols may not appear in the [Reference Gene Catalog](https://www.ncbi.nlm.nih.gov/pathogens/isolates/), though the [reference sequences](https://www.ncbi.nlm.nih.gov/pathogens/refgene/#subtype:POINT_DISRUPT) will appear there. -->
