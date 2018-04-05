This page explains how to find tRNA genes and add it's track to Genome Browser.

# Prerequisites
- tRNAscan-SE
- Infernal package
- tRNAscan-SEtoBED

_Note: this how-to applies for tRNAscan-SE version 2.0. You might need to check README or INSTALL files inside your installation package to see, how to install tRNAscan-SE and it's prerequisities properly_

## Installing Infernal

Inside tRNAscan-SE's README file, you will find Infernal package mentioned as it's only prerequisite

If you have homebrew or conda package manager installed on your machine, you can install Infernal using these commands:

#### Conda:

```sh
$ conda install -c bioconda infernal=1.1.2
```

#### Homebrew:
```sh
$ brew tap homebrew/science
$ brew install infernal
```

#### Otherwise:

1) Download [Infernal](http://eddylab.org/infernal/)
2) Run commands found in INSTALL file to install it

## Installing tRNAscan-SE

- download [tRNAscan-SE installation package](http://lowelab.ucsc.edu/tRNAscan-SE/)
- follow installation steps from INSTALL file

## tRNAscan-SEtoBED

- download [tRNAscan-SEtoBED.py](https://github.com/fmfi-genomika/genomika-2017/blob/master/rna/tRNAscan-SEtoBED.py)

This script reads `stdin`, converts it into BED format and outputs it to `stdout`

_Note: you will need Python3 installed in order to run this script_

# Scanning fasta file

Scanning a fasta file and converting it's output to `.bed` file can be done with a single command:

```sh
$ tRNAscan-SE YOUR_FASTA_FILE.fna | python tRNAscan-SEtoBED.py > tRNAs.bed
```

Runtime on my computer (MBP 2016 - 2GHz i5): 38 seconds

# Adding track to Genome Browser

1) Connect to genomika server via ssh
2) Copy `tRNAs.bed` file into `/gbdb/malGlo1/bed/tRNAgenes/` folder
3) Open `/kentsrc/trackDb/malGlo/malGlo1/trackDb.ra` file
4) Append track entry into this file. In our case, we appended:
```
track tRNAs
shortLabel tRNA Genes
longLabel Transfer RNA Genes Identified with tRNAscan-SE
group genes
visibility hide
color 0,20,150
type bed 12
nextItemButton on
priority 10
```
5) Run `hgsql` and use `show databases;` to see, what DB you will be using. In our case, it was `malGlo1`, but let's say it is `[DB_NAME]`
6) Run `hgLoadBed [DB_NAME] [tRNAs] /gbdb/malGlo1/bed/tRNAgenes/tRNAs.bed` to import our track into database. [tRNAs] is the track name we inserted into trackDb file. If you won't use the correct name, Genome Browser won't detect this new track.
7) Run `make alpha` to re-build Genome Browser with it's new track

And you are all done :)