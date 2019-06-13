
### Test your installation

Don't forget to run `./amrfinder -u` to download the latest database first.

Protein only search:
```bash
./amrfinder -p test_prot.fa -g test_prot.gff -O Campylobacter > test_prot.got
diff test_prot.expected test_prot.got
```

Nucleotide only search:
```bash
./amrfinder -n test_dna.fa -O Campylobacter > test_dna.got
diff test_dna.expected test_dna.got
```

There should be no differences in output


### Email

If you are still having trouble installing AMRFinderPlus or have any questions let us know by emailing us at pd-help@ncbi.nlm.nih.gov. 

*NOTE:* The handling of threading is incomplete, this version will not run on machines with < 4 cores.

# Usage: 

    # print a list of command-line options
    amrfinder --help 

    # Download the latest AMRFinderPlus database
    amrfinder -u
  
    # Protein AMRFinderPlus
    amrfinder -p <protein.fa> 

    # Translated nucleotide AMRFinderPlus genes
    amrfinder -n <assembly.fa>

    # protein AMRFinderPlus using GFF to get genomic coordinates
    amrfinder -p <protein.fa> -g <protein.gff> 

    # search for AMRFinderPlus genes and Campylobacter protein mutations
    amrfinder -p <protein.fa> -O Campylobacter 

    # Search for everything AMRFinderPlus can find:
    # AMR genes, plus genes, protein and nucleotide point mutations and combine results
    amrfinder -p <protein.fa> -O Campylobacter -g <protein.gff> -n <assembly.fa> 
    
The one fragile part of running combined nucleotide and protein analyses is the association between proteins and GFF file lines. AMRFinderPlus works with NCBI's public formats for those files, but since there's no standard for how to associate FASTA entries with GFF lines it can be finicky. If you have any problems email us at pd-help@ncbi.nlm.nih.gov with examples.
