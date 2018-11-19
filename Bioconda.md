# Installing via bioconda

First, install Bioconda. The full instructions may be found at the [Bioconda site](https://bioconda.github.io/). However, here is a synopsis:

```bash
~$ curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
~$ bash ./Miniconda3-latest-Linux-x86_64.sh # Follow prompts to accept license, choose install path, and allow the new bin directory to be added to .bashrc
~$ export PATH=$HOME/miniconda3/bin:$PATH # Change to match installion location, if not default.
~$ conda config --add channels defaults
~$ conda config --add channels bioconda
~$ conda config --add channels conda-forge
~$ conda install blast hmmer git cwltool pyyaml
~$ curl -s ftp.ncbi.nlm.nih.gov/pub/slottad/amr_binaries.tgz | tar xvz -C $HOME/tmp/miniconda3/bin
~$ git clone https://github.com/ncbi/amr.git
~$ cd amr
~/amr$ ./amrfinder -p test_prot.fa
```