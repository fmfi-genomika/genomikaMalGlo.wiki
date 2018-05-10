### step 1
get proteins. malGlo1 - name of database, ncbi_genes - table of genes
```
getRnaPred -peptides malGlo1 ncbi_genes 'all' proteins_malGlo1.fa
getRnaPred -peptides malSym1 ensGenesLocal 'all' proteins_malSym1.fa
```
### step 2
prepare sequences for subsequent comparison and alignment using lastdb.
`lastdb -p malGlo proteins_malGlo1.fa`

### step 3
create alignments between malGlo and malSym
`lastal -p BL62 malGlo proteins_malSym1.fa > haf.maf`

### step 4
copy useful scripts
```
cp /data/proteinChains/protein_psl_to_genome_psl.py ~
cp /data/proteinChains/select_maf_alignments.py ~
```

### step 5
Our score is betwwen 64 and 2000, we choose 500 as threshold
`python3 select_maf_alignments.py haf.maf 500 > alignments_500.maf`

### step 6
we need convert it to psl format
`maf-convert psl -p alignments_500.maf > align_500.psl`

### step 7
download information about both genomes, involves proteins positions and lengths of chomosones:
```
hgsql malGlo1 -B -e "SELECT chrom, size FROM chromInfo" > malGlo1_chrom_lengths.txt
hgsql malSym1 -B -e "SELECT chrom, size FROM chromInfo" > malSym1_chrom_lengths.txt
hgsql malGlo1 -B -e "SELECT * FROM ncbi_genes" > malGlo1_gene_positions.txt
hgsql malSym1 -B -e "SELECT * FROM ensGenesLocal" > malSym1_gene_positions.txt
```
### step 8
Create chains
`python3 protein_psl_to_genome_psl.py malGlo1_gene_positions.txt malSym1_gene_positions.txt malGlo1_chrom_lengths.txt malSym1_chrom_lengths.txt  align_500.psl > chains.psl`

### step 9
psl to chain
`pslToChain chains.psl align_500.chain`

### step 10
Fix bad coordinates on reverse strand. 
`perl -lane 'if ($F[0] eq "chain" && $F[9] eq "-") { ($F[10],$F[11]) = ($F[8]-$F[11], $F[8]-$F[10]); print join(" ", @F) } else { print }' align_500.chain > align_500v.chain`

### step 11
Insert chain table into database 
`hgLoadChain malGlo1 proteinChains align_500.chain`

### step 12
edit trackDb.ra
type chain - other chain
```
track proteinChains 
shortLabel Protein chains
longLabel Chains from protein alignments 
group varRep 
type chain malSym1
```
### step 13
Reload all tracks. From /kentsrc/trackDb/ 
`make alpha`