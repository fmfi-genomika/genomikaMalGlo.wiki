The goal is to display the results of measurement of expression (amount of mRNA) by RNA-seq.

**Inputs**: sra_data.fasta, GCF_000181695.1_ASM18169v1_genomic.fna, GCF_000181695.1_ASM18169v1_genomic.gff, chrom.sizes

**Output**: rnaSeq.bw

## Step 1: download reads
https://trace.ncbi.nlm.nih.gov/Traces/sra/?view=search_seq_name&exp=SRX1074608&run=&m=search&s=seq

## Step 2: generate genome index
We have a very small genome and `--genomeSAindexNbases` must be scaled down. See [manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf).

`STAR --runThreadN 4 --runMode genomeGenerate --genomeDir index --genomeFastaFiles GCF_000181695.1_ASM18169v1_genomic.fna --sjdbGTFfile GCF_000181695.1_ASM18169v1_genomic.gff --genomeSAindexNbases 10`

## Step 3: align reads to genome
`STAR` can run out of memory during sort, you can limit used memory with `--limitBAMsortRAM`.

`STAR --runThreadN 4 --genomeDir index --readFilesIn sra_data.fasta --outSAMtype BAM SortedByCoordinate --outWigType wiggle --outWigStrand Unstranded --limitBAMsortRAM 4000000000`

## Step 4: convert wig to bigwig
`wigToBigWig Signal.UniqueMultiple.str1.out.wig chrom.sizes rnaSeq.bw`

## Step 5: move `rnaSeq.bw` to proper directory
`mv rnaSeq.bw /gbdb/malGlo1/`

## Step 6: create table and add path to rnaSeq.bw - after running `hgsql malGlo1`
`create table rnaSeq (fileName varchar(255) not null);`

`insert into rnaSeq values ('/gbdb/malGlo1/rnaSeq.bw');`

## Step 7: change `trackDb.ra`
```
track rnaSeq
shortLabel RNA-seq coverage
longLabel RNA-seq coverage
visibility dense
group rna
type bigWig 0 500
```