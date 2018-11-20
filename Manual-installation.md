# Manual installation summary

Manual installation is available for people who have all prerequisites (BLAST, HMMER, Perl) already installed. Alternatively we have [instructions to use Bioconda](Bioconda) to install prerequisites. These instructions include downloading the Linux binaries, but the source code is available via git at http://github.com/ncbi/amr if you would like to compile it yourself (we use gmake and g++). 

# Prerequisites

Executables must be in your path for AMRFinder to work. Code is included below to verify that all of the prerequisites are in your path.

### [HMMER](http://hmmer.org/)
To make sure HMMER is working and in your path try running:
```
hmmsearch -h
``` 

### [BLAST+](https://www.ncbi.nlm.nih.gov/books/NBK279690/)
To make sure blast is in your path try running:
```
blastp -version
```
See the link above for installation instructions.

### [Perl](https://www.perl.org/)
To make sure perl is installed and in your path try running: 
```
perl -v
``` 
AMRFinder also requires the Net::FTP module, to confirm it's installed run:
```
perldoc -lm Net::FTP
```

### Installation

1. Download AMRFinder:
```
mkdir amrfinder && cd amrfinder
curl -sL https://ftp.ncbi.nlm.nih.gov/pathogen/Technical/AMRFinder_technical/amrfinder_binaries_v1.0.tgz | tar xvz
```

2. Download the latest database version
```
./amrfinder.pl -U
```

3. Add the AMRFinder directory to your path
```
export PATH=$HOME/amrfinder:$PATH
```

4. Test the installation
```bash
./amrfinder.pl -p test_prot.fa -g test_prot.gff
```

If it doesn't work run the commands in the [Prerequisites section](#prerequisites) above to confirm they're installed and in your path then try running amrfinder again. If it still doesn't work email us at pd-help@ncbi.nlm.nih.gov.
