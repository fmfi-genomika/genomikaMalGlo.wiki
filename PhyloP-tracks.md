THIS IS A DRAFT

Download and install [Phast](http://compgen.cshl.edu/phast/), but it should be accessible on ge

Need to know, what the tree looks like:

`((malRes1 malGlo1) ((((malSym1 (malDer1 malCap1)) malEqu1) malNana1) malPac1))`

And add commas

`((malRes1,malGlo1),((((malSym1,(malDer1,malCap1)),malEqu1),malNana1),malPac1))`

Run phyloFit and phyloP

`phyloFit --tree "((malRes1,malGlo1),((((malSym1,(malDer1,malCap1)),malEqu1),malNana1),malPac1))" --msa-format MAF aln.maf`

We get pholyFit.mod out of this, 5 mins locally, cca 20 minutes on genomika server

`phyloP --msa-format MAF phyloFit.mod aln.maf > report.txt`

Output of this is

`ERROR: bad character in alignment ('Y')`