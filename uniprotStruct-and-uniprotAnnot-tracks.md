## Step 1: get proteins from database
```bash
getRnaPred -peptides malGlo1 ncbi_genes 'all' proteins_malGlo1.fa
```

## Step 2: Download MalGlo xml and uniprot fasta file
Download xml and fasta file for MalGlo from http://www.uniprot.org/proteomes/UP000008837

Note, we renamed the fasta file to `uniprot_malGlo.fasta`.
```bash
wget http://www.uniprot.org/uniprot/?query=proteome:UP000008837&compress=yes&force=true&format=fasta
wget http://www.uniprot.org/uniprot/?query=proteome:UP000008837&compress=yes&force=true&format=xml
```


## Step 3: get protein positions
```bash
hgsql malGlo1 -B -e "SELECT * FROM ncbi_genes" > malGlo1_gene_positions.txt
```

## Step 4: get correspondence between uniprot gene notation and local gene notation
Get python3 script `parse_psl_matches.py` from https://github.com/fmfi-genomika/genomika-2017/tree/master/uniprot_scripts
```bash
blat proteins_malGlo1.fa uniprot_malGlo.fasta -prot output_malGlo1.psl
python3 parse_psl_matches.py output_malGlo1.psl > mapping_malGlo1.txt
```

## Step 5: get positions of uniprot data segments in local gene notation
Get python3 script `eval_uniprot_positions.py` from https://github.com/fmfi-genomika/genomikaMalGlo
```bash
python3 eval_uniprot_positions.py 'uniprot-proteome%3AUP000001300.xml' mapping_malGlo1.txt malGlo1_gene_positions.txt malGlo1_uniprot
```

## Step 6: get these .bed tracks into DB (as usual, as in `Get PFAM data`

### Add a record into `trackDb.ra`
```
track uniprotStruct
shortLabel uniProtStruct (L)
longLabel uniProt/Structure annotation (Local)
group genes
visibility full
autoScale Off
maxHeightPixels 128:36:16
graphTypeDefault Bar
gridDefault OFF
windowingFunction Mean
color 0,0,0
altColor 128,128,128
viewLimits 30:70
type bed 12
html uniprotStruct

track uniprotAnnot
shortLabel uniProtAnnot (L)
longLabel uniProt Protein annotations (Local)
group genes
visibility full
autoScale Off
maxHeightPixels 128:36:16
graphTypeDefault Bar
gridDefault OFF
windowingFunction Mean
color 0,0,0
altColor 128,128,128
viewLimits 30:70
type bed 12
html uniprotAnnot
```

### load data into db
```bash
hgLoadBed malGlo1 uniprotStruct malGlo1_uniprot_structure.bed -tab
hgLoadBed malGlo1 uniprotAnnot malGlo1_uniprot_protein.bed -tab
```

### run `make alpha`
```bash
cd /kentsrc/kent/src/hg/makeDb/trackDb
make alpha
```