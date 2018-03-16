This page explains how to add protein coding gene track from NCBI RefSeq to DB step by step. We followed steps given on the wiki page [How to add track to DB and display it on page](https://github.com/bbrejova/genomika-2017/wiki/How-to-add-track-to-DB-and-display-it-on-page), [Protein coding genes from EnsembleFungi](https://github.com/bbrejova/genomika-2017/wiki/Protein-coding-genes-from-EnsembleFungi) and [Protein coding genes from NCBI RefSeq](https://github.com/fmfi-genomika/genomika-2017/wiki/Protein-coding-genes-from-NCBI-RefSeq) with little modifications.

## **Malassezia globosa  genome ([malGlo](https://www.ncbi.nlm.nih.gov/genome/701?genome_assembly_id=30575))**
### Adding track to DB
* Download [gff file](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/181/695/GCF_000181695.1_ASM18169v1/GCF_000181695.1_ASM18169v1_genomic.gff.gz).
* Convert gff file to gtf file with script [gff3togtf.pl](https://github.com/bbrejova/genomika-2017/blob/master/track_scripts/gff3togtf.pl). Name of my file in gtf format is saccer.gtf
`perl gff3togtf.pl GCF_000181695.1_ASM18169v1_genomic.gff > malGlo.gtf 2> malGlo.gtf.err`
* Create folder for track for example `/data/malGlo/NCBI` and put your file in gtf format and files which were created by script there.
* Check whether the `PROTEIN_ID` is unique per each chromosome name

```
$ cat malGlo1.gtf |sed -e 's#^.*transcript_id\s"##g' | sed -e 's#";.*\sPROTEIN_ID "# #' | sed -e 's#";.*$##' | awk '{print $2 " " $1}' | sort | uniq | awk '{print $1}' | wc -l
4286
$ cat malGlo1.gtf |sed -e 's#^.*transcript_id\s"##g' | sed -e 's#";.*\sPROTEIN_ID "# #' | sed -e 's#";.*$##' | awk '{print $2 " " $1}' | sort | uniq | awk '{print $1}' | uniq | wc -l
4286
```
* Update the transcript_id (in the last column) with `PROTEIN_ID`:

```
cat malGlo1.gtf | perl -lne 'my @p = split("\t", $_); $p[0] =~ s/^chr//; my ($pid) = $_ =~ /PROTEIN_ID "([^"]+)"/; $p[8] = ($p[8] =~ s/transcript_id "[^"]+"/transcript_id "$pid"/r); print(join("\t", @p))' > malGlo1_better_names.gtf
```

* Convert the file to Gene Pred format

```
gtfToGenePred malGlo1_better_names.gtf malGlo1_better_names.gp
```

* Load it in
```
hgLoadGenePred malGlo1 ncbi_genes malGlo1_better_names.gp
```

* Correct otherFeatures names with command: 

```bash
cat otherFeatures.bed | sed -re "s/(transcript:)([-a-zA-Z0-9\(\)]+)(\t[0-9\.]\t[-\+\.]\t[-a-zA-Z0-9\(\)]+,\smRNA)/\2_mRNA\3/" > otherFeatures.roman.bed
```

* Create sql file `othersTrackRefSeq_local.sql`:

```sql
CREATE TABLE othersTrackRefSeq_local (
    bin smallint not null,	# Index field
    chrom varchar(255) not null,	# Chromosome in chrNN format
    chromStart int not null,	# Start (zero based)
    chromEnd int not null,	# End (non-inclusive)
    name varchar(255) not null,	# Feature name
    score int not null,	# Always 0
    strand char(1) not null,	# Strand: +, - or .
    type varchar(255) not null,	# Feature type
              #Indices
    INDEX(chrom(8),bin),
    INDEX(name(12))
);
```

* Copy track to DB with: 
```
hgLoadBed -allowStartEqualEnd malGlo1 othersTrackRefSeq_local otherFeatures.roman.bed -tab -sqlTable=othersTrackRefSeq_local.sql
```

### Update and show
* Write your track info into: `/kentsrc/trackDb/malGlo/malGlo1/trackDb.ra`
* Gene track for malGlo1 genes:

```
track ncbi_genes
shortLabel Genes from NCBI
longLabel Protein-Coding Genes from NCBI
group genes
priority 39
visibility pack
color 0,0,255
type genePred
hgGene on
hgsid on
#directUrl /cgi-bin/hgGene?hgg_gene=%s&hgg_chrom=%s&hgg_start=%d&hgg_end=%d&hgg_type=%s&db=%s
exonArrows on
```

* Other features track for malGlo1:

```
track othersTrackRefSeq_local
shortLabel RefSeq Other (local)
longLabel Other Features from NCBI RefSeq
group genes
priority 39.1
visibility pack
color 26,175,0
type bed 6 +
exonArrows on
```

* Go back to directory `/kentsrc/trackDb/` and `make alpha`