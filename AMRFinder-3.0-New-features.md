# Features
* Select point mutations for antibiotic resistance from Salmonella, E. coli, or Campylobacter
    * Protein mutations in: 50S_L22 protein, acrB, acrR, basR, cmeR, cyaA, fabG, fabI, folP, gyrA, gyrB, lon, marR, murA, nfsA, ompF, parC, parE, pmrA, pmrB, ptsI, ramR, rpoB, rpsL, soxR, soxS, tufA, uhpA, uhpT
    * Nucleotide mutations in 16S and 23S rRNA
    * Included point mutations are listed in the reference gene database (https://www.ncbi.nlm.nih.gov/pathogens/isolates#/refgene/)
* New "Plus" genes 
    * virulence factors
    * biocide resistance
    * metal resistance
    * heat resistance
* Combined and integrated results from nucleotide and protein searches

# Installation
I put some installation instructions at https://github.com/evolarjun/amr/wiki/Installing-AMRFinder

*NOTE:* The handling of threading is incomplete, this version will not run on machines with < 4 cores.

Usage: 

    # print a list of command-line options
    amrfinder --help 

    # Download the latest AMRFinder plus database
    amrfinder -u
  
    # Protein AMRFinder with "plus" genes
    amrfinder -p <protein.fa> 

    # Translated nucleotide AMRFinder with "plus" genes
    amrfinder -n <assembly.fa>

    # protein AMRFinder using GFF to get genomic coordinates
    amrfinder -p <protein.fa> -g <protein.gff> 

    # search for AMR genes and Campylobacter protein mutations
    amrfinder -p <protein.fa> -O Campylobacter 

    # search for AMR genes, plus genes, protein and nucleotide point mutations and combine results
    amrfinder -p <protein.fa> -O Campylobacter -g <protein.gff> -n <assembly.fa> 
    
