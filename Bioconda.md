# Installing via Bioconda

First, install Bioconda. The full instructions may be found at the [Bioconda site](https://bioconda.github.io/). However, here is a synopsis:

```bash
~$ curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
~$ bash ./Miniconda3-latest-Linux-x86_64.sh # Follow prompts to accept license, choose install path, and allow the new bin directory to be added to .bashrc
~$ export PATH=$HOME/miniconda3/bin:$PATH # Change to match installation location, if not default.
~$ conda config --add channels defaults
~$ conda config --add channels bioconda
~$ conda config --add channels conda-forge
```

Then use conda to install the prerequisites

```bash
~$ conda install -y blast hmmer perl
```

Download and test AMRFinder

```bash
~$ mkdir amr && cd amr
~/amr$ curl -sL https://ftp.ncbi.nlm.nih.gov/pathogen/Technical/AMRFinder_technical/amrfinder_binaries_v1.0.tgz | tar xvz 
~/amr$ ./amrfinder.pl -U
~/amr$ ./amrfinder.pl -p test_prot.fa
```