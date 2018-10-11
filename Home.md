# NCBI Antimicrobial Resistance Gene Finder (alpha)

## Overview

This software and the accompanying database are designed to find acquired
antimicrobial resistance genes in protein or nucleotide sequences.

## Mechanism

AMRFinder can be run in two modes with protein sequence as input or with DNA
sequence as input. When run with protein sequence it uses both BLASTP and HMMER
to search protein sequences for AMR genes along with a hierarchical tree of
gene families to classify and name novel sequences. With nucleotide sequences
it uses BLASTX translated searches and the hierarchical tree of gene families.

[[Running AMRFinder]]  
[[Methods]]  

## Installation

To run AMRFinder you will need Linux, Docker, and CWL (Common Workflow
Language). We provide instructions here for two installation modes. One
using Docker and the other using the docker emulator uDocker. We recommend the
Docker installation, but installing Docker requires root, so we have made
AMRFinder also compatible with uDocker and included instructions for uDocker
installation as well. AMRFinder runs considerably slower under uDocker than 
Docker.

See the [[Installation Instructions|Installing AMRFinder]] for details.

## Help

If you have questions that are not answered here please email us at pd-help@ncbi.nlm.nih.gov
