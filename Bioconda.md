# Installing via bioconda

First, install Bioconda. The full instructions may be found at the [Bioconda site](https://bioconda.github.io/). However, here is a synopsis:

```bash
$ curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
$ export PATH=$HOME/miniconda3/bin:$PATH
$ conda config --add channels defaults
$ conda config --add channels bioconda
$ conda config --add channels conda-forge
$ conda install cwltool blast hmmer git
```