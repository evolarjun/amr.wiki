### Installation summary

The AMR Finder only runs on Linux and depends upon two main pieces of
software, Docker and CWL (Common Workflow Language). 

We briefly show two possible routes to installation, one using docker and one
using uDocker. Docker (http://docker.com) requires root to install, so we have
also made AMRFinder compatible with uDocker
(https://github.com/indigo-dc/udocker).

Note that uDocker requires python2. AMRFinder itself is compatible with 
either Python 2 or 3. 

There are two parts to installing AMRFinder. Installing the code itself and 
installing the prerequisites. 


Prerequisites:
   - python2 or python3 (uDocker requires python2)
   - docker or uDocker
   - subversion
   - python packages
        - wheel
        - setuptools
        - PyYAML 
        - cwlref-runner
        - cwltool

### Quick start

If you have all of the prerequisites installed you can skip straight to the [[Quick start|Quick-start]].

### Prerequisites

You will need to install the prerequisites if they're not already installed on
your system.

e.g.,

The instructions that follow use subversion (svn), pip, docker, and virtualenv. Check you have these installed with:

```shell
~$ svn --version
~$ pip --version
~$ virtualenv --version
~$ docker run hello-world
```
If pip is not installed see https://pip.pypa.io/en/stable/installing/ for installation instructions.

Virtualenv can be easily installed with pip:

```shell 
~$ pip install virtualenv
```

To create a virtualenv for your installation of CWL and AMRFinder:

```shell
~$ virtualenv --python=python2 cwl
```
(Note that if you're running python2 by default you will skip the '--python=python2')

### Installing subversion

Your sysadmin can help you install subversion using whatever method is preferred on your system. For example with an Ubuntu distribution you could use:

```shell
~$ sudo apt install subversion
```

### Installing CWL

```shell
~$ source cwl/bin/activate
(cwl) ~$ pip install -U wheel setuptools
(cwl) ~$ pip install -U cwltool[deps] PyYAML cwlref-runner
```

### Installing Docker

It is recommended that you install Docker instead of the more limited uDocker.
Detailed instructions may be found on the docker website. [Docker
Install](https://docs.docker.com/install/). Please install the latest version
of docker, it is usually newer than the one that comes with your distribution.
Note that it requires root access to install, and the user who will be running
the software will need to be in the docker group. The required docker
containers images will download automatically the first time the pipeline runs.
Afterwards, they will be cached and subsequent runs will execute much faster.

As an example of how to install Docker under Ubuntu. This needs to be executed by a user with root access (e.g., your sysadmin).

```shell
~$  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
~$  sudo apt-key fingerprint 0EBFCD88
~$  sudo add-apt-repository    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
>   $(lsb_release -cs) \
>   stable"
~$  sudo apt-get install docker-ce
~$  sudo groupadd docker
~$  sudo usermod -aG docker $USER
~$  exit
  # need to exit and log in again to pick up new group
```

To test your Docker installation try:

```{shell}
~$ docker run hello-world
```
You should see a message that starts with:

> Hello from Docker!
> This message shows that your installation appears to be working correctly.

### Installing uDocker

UDocker compatibility is provided only because some servers may have security
policies that make it difficult to install Docker. We recommend the docker
installation if possible.

A simple example of how you might install uDocker given the virtualenv we
created above:

```shell
~$ source cwl/bin/activate   # to enter the virtualenv
(cwl) ~$ curl https://raw.githubusercontent.com/indigo-dc/udocker/master/udocker.py > cwl/bin/udocker
(cwl) ~$ chmod u+rx cwl/bin/udocker
(cwl) ~$ udocker install
```
Your mileage may vary, as the required set of package dependencies will
be different from system to system, depending upon what is already
installed. Note that we support both Python 2 & 3, however, uDocker
only works with Python 2.

To test your uDocker installation:

```{shell}
~$ docker run hello-world
```
You should see a message that starts with:

> Hello from Docker!
> This message shows that your installation appears to be working correctly.

### Retrieving the AMR software

The AMRFinder software is available at GitHub at https://github.com/ncbi/pipelines/tree/master/amr_finder,
and can be retrieved with svn like:

```shell
~$ svn co https://github.com/ncbi/pipelines/trunk/amr_finder
```


### Initial test run

```shell
~$ source ~/cwl/activate  # activate the virtualenv
(cwl) ~$ cd amr_finder
(cwl) ~/amr_finder$ ./amrfinder -p test_prot.fa
```

### Shell script to run virtualenv before running amrfinder.

Because we used a virtualenv we might want to use a tiny shell script to
invoke amrfinder:

```shell
#!/bin/sh

source $HOME/cwl/bin/activate   # activate virtualenv
$HOME/amr_finder/amrfinder $@
```

### Testing your installation

A small set of test data are included with AMRFinder just to make sure things
are working

```shell
~$ source cwl/bin/activate   # to enter the virtualenv
(cwl) ~$ cd amr_finder
(cwl) ~$ ./amrfinder -p test_prot.fa -g test_prot.gff
```
You should see something like:

    Target identifier  Contig id Start Stop Strand Gene symbol Protein name                                   Method  Target length Reference protein length % Coverage of reference protein % Identity to reference protein Alignment length Accession of closest protein Name of closest protein                                             HMM id     HMM description                                Cross-origin length
    blaOXA-436_partial contig1    4001 4699      + blaOXA      OXA-48 family class D beta-lactamase           PARTIAL           233                      265                           87.92                          100.00              233 WP_058842180.1               OXA-48 family carbapenem-hydrolyzing class D beta-lactamase OXA-436 NF000387.2 OXA-48 family class D beta-lactamase           NA
    blaPDC-114_blast   contig1    2001 3191      + blaPDC      PDC family class C beta-lactamase              BLAST             397                      397                          100.00                           99.75              397 WP_061189306.1               class C beta-lactamase PDC-114                                      NF000422.2 PDC family class C beta-lactamase              NA
    blaTEM-156         contig1       1  858      + blaTEM-156  class A beta-lactamase TEM-156                 ALLELE            286                      286                          100.00                          100.00              286 WP_061158039.1               class A beta-lactamase TEM-156                                      NF000531.2 TEM family class A beta-lactamase              NA
    nimIJ_hmm          contig1    1001 1495      + nimIJ       NimIJ family nitroimidazole resistance protein HMM               165                       NA                              NA                              NA               NA NA                           NA                                                                  NF000262.1 NimIJ family nitroimidazole resistance protein NA
    vanG               contig1    5001 6047      + vanG        D-alanine--D-serine ligase VanG                EXACT             349                      349                          100.00                          100.00              349 WP_063856695.1               D-alanine--D-serine ligase VanG                                     NF000091.3 D-alanine--D-serine ligase VanG                NA


```shell
~$ ./amrfinder -n test_dna.fa
```

You should see something like:

    Target identifier      Contig id              Start Stop Strand Gene symbol Protein name                         Method  Target length Reference protein length % Coverage of reference protein % Identity to reference protein Alignment length Accession of closest protein Name of closest protein                                             HMM id     HMM description                      Cross-origin length
    blaOXA-436_partial_cds blaOXA-436_partial_cds   101  802      + blaOXA      OXA-48 family class D beta-lactamase PARTIAL           234                      265                           88.30                          100.00              234 WP_058842180.1               OXA-48 family carbapenem-hydrolyzing class D beta-lactamase OXA-436 NF000387.2 OXA-48 family class D beta-lactamase NA
    blaPDC-114_blast       blaPDC-114_blast           1 1191      + blaPDC      PDC family class C beta-lactamase    BLAST             397                      397                          100.00                           99.75              397 WP_061189306.1               class C beta-lactamase PDC-114                                      NF000422.2 PDC family class C beta-lactamase    NA
    blaTEM-156             blaTEM-156               101  958      + blaTEM-156  class A beta-lactamase TEM-156       ALLELE            286                      286                          100.00                          100.00              286 WP_061158039.1               class A beta-lactamase TEM-156                                      NF000531.2 TEM family class A beta-lactamase    NA
    vanG                   vanG                     101 1147      + vanG        D-alanine--D-serine ligase VanG      EXACT             349                      349                          100.00                          100.00              349 WP_063856695.1               D-alanine--D-serine ligase VanG                                     NF000091.3 D-alanine--D-serine ligase VanG      NA
