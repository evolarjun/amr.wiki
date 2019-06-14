The [[bioconda installation|Install with bioconda]] doesn't yet include the test files, so you can use the following commands to download them:

```bash
curl -O https://raw.githubusercontent.com/ncbi/amr/v3b/test_dna.fa \
        https://raw.githubusercontent.com/ncbi/amr/v3b/test_prot.fa \
        https://raw.githubusercontent.com/ncbi/amr/v3b/test_prot.gff \
        https://raw.githubusercontent.com/ncbi/amr/v3b/test_both.expected \
        https://raw.githubusercontent.com/ncbi/amr/v3b/test_dna.expected \
        https://raw.githubusercontent.com/ncbi/amr/v3b/test_prot.expected 
```

With the [[binary installation|Install with binary]] and the [[Source code installation|Compile from source]] we include the test files. To run the following tests you should be in the AMRFinder installation directory (usually named `amr` or `amrfinder`).  Make sure the dependencies blast and HMMER executable and in your path. To do that you may need to run `source ~/miniconda3/bin/activate` if you installed via bioconda. 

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

Full combined search:
```bash
./amrfinder -n test_dna.fa -p test_prot.fa -g test_prot.gff -O Campylobacter > test_both.got
diff test_both.got test_both.expected
```

There should be no differences in output.

## Troubleshooting

The most common issues are that the AMRFinderPlus can't find blast or HMMER binaries. Make sure you can run the following:

```bash
blastp -help
```
If that does not print out a long help message from blastp then AMRFinder may not know where to find your blast executables. If you installed blast via bioconda then running `source ~/miniconda3/bin/activate` may fix this issue.

```bash
hmmsearch -h
```
If that command doesn't print a help message from HMMER then AMRFinder may not know where to find the HMMER executables.  If you installed HMMER via bioconda then running `source ~/miniconda3/bin/activate` may fix this issue.

## Email

If you are still having trouble installing AMRFinderPlus or have any questions let us know by emailing us at pd-help@ncbi.nlm.nih.gov. 
