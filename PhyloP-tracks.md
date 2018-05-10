1) Download and install [Phast](http://compgen.cshl.edu/phast/), but it should be accessible on genomika

2) We need to know, what the tree looks like (from previous task):

```
((malRes1 malGlo1) ((((malSym1 (malDer1 malCap1)) malEqu1) malNana1) malPac1))
```

3) For our purposes, we need to have it separated with commas:

```
((malRes1,malGlo1),((((malSym1,(malDer1,malCap1)),malEqu1),malNana1),malPac1))
```

4) Run phyloFit and phyloP, where aln.maf is alignment from previous task

```
phyloFit --tree "((malRes1,malGlo1),((((malSym1,(malDer1,malCap1)),malEqu1),malNana1),malPac1))" --msa-format MAF aln.maf
```

We get pholyFit.mod out of this (it takes 5 mins locally, cca 20 minutes on genomika server)

5)

```
phyloP --msa-format MAF phyloFit.mod aln.maf > report.txt
```
in our case, this phyloP didn't work right away because .maf file contained characters like "Y, W, R, M, ..."
We therefore replaced all characters other than ACGTacgtNn with N in order to make it work

(1.5 mins locally, 6 mins on genomika server)

6)
Then execute scripts located here: https://github.com/fmfi-genomika/genomika-2017/tree/master/phast_scripts
```
./doPhyloFit.sh "((malRes1,malGlo1),((((malSym1,(malDer1,malCap1)),malEqu1),malNana1),malPac1))"
./doPhyloP.sh
```
We advise you to read the code of those scripts to make sure you have the right files in the right directories
We had to get the maf file split into multiple files, which these scripts expect to have

A single maf file can be split using `mafSplit -byTarget -useFullSequenceName ignore.bed chrom_split/ aln.maf`

The following command didnt work on MacOS (-format -1 is not recognized), we had to do it on genomika:
```
ls wigs/* -format -1 | xargs cat | wigEncode stdin phyloP7way.wig phyloP7way.wib > wigEncode.log 2>&1 &
```

7) Add it to database:
```
hgLoadWiggle malGlo1 phyloP7way_local phyloP7way.wig -pathPrefix=/data/malGlo/phyloP7wayTrack
```

8) Create trackDb record in `kentsrc/trackDb/malGlo/malGlo1/trackDb.ra` with:

```
track phyloP7way_local
shortLabel Multiz7way Cons. (local)
longLabel Multiz7way Conservation by PhyloP (local)
group compGeno
visibility full
noInherit on
configurable on
type wig -14.08 6.42
maxHeightPixels 100:50:11
viewLimits -4:4
autoScale off
spanList 1
windowingFunction mean
color 40,40,120
altColor 120,40,40
```

9) rebuild genome browser

```
make alpha
```

THIS IS A DRAFT

`
hgLoadWiggle sacCer3 phyloPalign_local phyloPalign.wig -pathPrefix=/data/sacCer3/phyloPalignTrack
`

```
track phyloPalign_local
shortLabel Align Cons. (local)
longLabel New Alignment Conservation by PhyloP (local)
group compGeno
visibility full
noInherit on
configurable on
type wig -14.08 6.42
maxHeightPixels 100:50:11
viewLimits -4:4
autoScale off
spanList 1
windowingFunction mean
color 40,40,120
altColor 120,40,40
```