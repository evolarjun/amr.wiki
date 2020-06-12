Several users have asked questions about running AMRFinderPlus and/or modifying the output in various ways. AMRFinderPlus hews to UNIX traditions for command-line programs so there are many ways to modify the way it is run. Most of these assume standard UNIX utilities and the bash shell.


### Combine mutliple AMRFinderPlus output files prepending each line with the filename

When running AMRFinderPlus on many assemblies it is often useful to combine the output from many runs into one file with an additional column for an assembly identifier. There are a few ways to do this outlined in the [github issue](https://github.com/ncbi/amr/issues/25). 

The following assumes the files you want to combine are named `*.amrfinder`. It will create a file named combined.tsv that contains all of the AMRFinderPlus files combined.

```
h=$(head -1 $(ls *.amrfinder | head -1))
echo $'filename\t' "$h" > combined.tsv
grep -v '^Protein identifier' *.amrfinder | sed 's/:/\t/'  >> combined.tsv
```

### Use a bash loop to run on a number of files serially

This assumes that you're 
