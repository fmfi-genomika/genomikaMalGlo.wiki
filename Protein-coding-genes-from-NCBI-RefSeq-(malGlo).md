This page explains how to add protein coding gene track from NCBI RefSeq to DB step by step. We followed steps given on the wiki page [How to add track to DB and display it on page](https://github.com/bbrejova/genomika-2017/wiki/How-to-add-track-to-DB-and-display-it-on-page), [Protein coding genes from EnsembleFungi](https://github.com/bbrejova/genomika-2017/wiki/Protein-coding-genes-from-EnsembleFungi) and [Protein coding genes from NCBI RefSeq](https://github.com/fmfi-genomika/genomika-2017/wiki/Protein-coding-genes-from-NCBI-RefSeq) with little modifications.

## **Malassezia globosa  genome ([malGlo](https://www.ncbi.nlm.nih.gov/genome/701?genome_assembly_id=30575))**
### Adding track to DB
* Download [gff file](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/181/695/GCF_000181695.1_ASM18169v1/GCF_000181695.1_ASM18169v1_genomic.gff.gz).
* Convert gff file to gtf file with script [gff3togtf.pl](https://github.com/bbrejova/genomika-2017/blob/master/track_scripts/gff3togtf.pl). Note that the name of my file in gtf format is `malGlo.gtf`

```
perl gff3togtf.pl GCF_000181695.1_ASM18169v1_genomic.gff > malGlo.gtf 2> malGlo.gtf.err
```
* Create folder for track for example `/data/malGlo/NCBI` and put your file in gtf format and files which were created by script there.
* Check whether the `PROTEIN_ID` is unique per each `transcript_id`

```
$ cat malGlo1.gtf |sed -e 's#^.*transcript_id\s"##g' | sed -e 's#";.*\sPROTEIN_ID "# #' | sed -e 's#";.*$##' | awk '{print $2 " " $1}' | sort | uniq | awk '{print $1}' | wc -l
4286
$ cat malGlo1.gtf |sed -e 's#^.*transcript_id\s"##g' | sed -e 's#";.*\sPROTEIN_ID "# #' | sed -e 's#";.*$##' | awk '{print $2 " " $1}' | sort | uniq | awk '{print $1}' | uniq | wc -l
4286
```

The same number outputed in both cases above suggest `PROTEIN_ID` is indeed unique.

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

**Note**: the wiki page we followed while creating this wiki page (mentioned in the beginning) also described how to add the so called "otherFeatures" track. However, we found out that this track was not useful in the case of `malGlo` and thus this part has been omitted from the wiki page.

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


* Go back to directory `/kentsrc/trackDb/` and `make alpha`