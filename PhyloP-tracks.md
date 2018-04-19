THIS IS A DRAFT

1) Download and install [Phast](http://compgen.cshl.edu/phast/), but it should be accessible on ge

Need to know, what the tree looks like:

```
((malRes1 malGlo1) ((((malSym1 (malDer1 malCap1)) malEqu1) malNana1) malPac1))
```

And add commas

```
((malRes1,malGlo1),((((malSym1,(malDer1,malCap1)),malEqu1),malNana1),malPac1))
```

2) Run phyloFit and phyloP

```
phyloFit --tree "((malRes1,malGlo1),((((malSym1,(malDer1,malCap1)),malEqu1),malNana1),malPac1))" --msa-format MAF aln.maf
```

We get pholyFit.mod out of this (it takes 5 mins locally, cca 20 minutes on genomika server)

3)

```
phyloP --msa-format MAF phyloFit.mod aln.maf > report.txt
```

in our case, .maf file contained characters like "Y, W, R, M, ..." and they had to be replaced with "N" in order to make phyloP work

(1.5 mins locally, 6 mins on genomika server)

4)
Then execute scripts located here: https://github.com/fmfi-genomika/genomika-2017/tree/master/phast_scripts
```
./doPhyloFit.sh "((malRes1,malGlo1),((((malSym1,(malDer1,malCap1)),malEqu1),malNana1),malPac1))"
./doPhyloP.sh
```
We get an error:

```
warning: maf_read: MAF file must be sorted with respect to reference sequence if store_order=TRUE.  Ignoring out-of-order blocks
ERROR maf_read_subset: invalid idx_offset -2
```