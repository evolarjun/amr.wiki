# Quick start

These instructions assume that you have python, pip, and docker installed. We provide more details about how to install these prerequisites on the [[Installing AMRFinder page|Installing-AMRFinder]]. 

```shell
~$ virtualenv --python=python2 ~/cwl
~$ source ~/cwl/bin/activate
(cwl) ~$ pip install -U wheel setuptools
(cwl) ~$ pip install -U cwltool[deps] PyYAML cwlref-runner
(cwl) ~$ svn co https://github.com/ncbi/pipelines/trunk/amr_finder
(cwl) ~$ cd amr_finder
(cwl) ~/amr_finder$ ./amrfinder -p test_prot.fa
```
