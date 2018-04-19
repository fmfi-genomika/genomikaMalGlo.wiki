The goal is to create chains from malGlo to malSym.

**Inputs**: malGlo1.fa, malSym1.fa

**Output**: firstSecond.chain

## Step 1: prepare sequences for subsequent alignment
`lastdb malGlo1.fa malGlo1.fa`

## Step 2: find chains between sequences
`lastal malGlo1.fa malSym1.fa -E 1e-20 > malGloToMalSym.maf`

## Step 3: convert to psl format
`maf-convert psl malGloToMalSym.maf > tmp.psl`

## Step 4: keep only alignments of length at least 100 in both sequences
`perl -lane 'die unless @F==21; $s = $F[12]-$F[11]<100 || $F[16]-$F[15]<100; print unless $s' tmp.psl > tmp100.psl`

## Step 5: convert to chain records
`pslToChain tmp100.psl malGloToMalSym_tmp.chain`

## Step 6: fix bad coordinates on reverse strand
`perl -lane 'if ($F[0] eq "chain" && $F[9] eq "-") { ($F[10],$F[11]) = ($F[8]-$F[11], $F[8]-$F[10]); print join(" ", @F) } else { print }' malGloToMalSym_tmp.chain > malGloToMalSym.chain`

## Step 7: load into database `malGlo1` and table `malGloToMalSym`
`hgLoadChain malGlo1 malGloToMalSym malGloToMalSym.chain`

## Step 8: change `trackDb.ra`
```
track malGloToMalSym
shortLabel Chains between malGlo and malSym
longLabel Chains between malGlo and malSym
visibility dense
type chain malSym1
```