We want to add new organism Malassezia globosa.

This is what you should do if you want to replicate this process:

1. Download data from [ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/181/695/GCF_000181695.1_ASM18169v1/GCF_000181695.1_ASM18169v1_genomic.fna.gz](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/181/695/GCF_000181695.1_ASM18169v1/GCF_000181695.1_ASM18169v1_genomic.fna.gz). We used `GCF_000181695.1_ASM18169v1_genomic.fna.gz`.

2. Unzip it and you get `GCF_000181695.1_ASM18169v1_genomic.fna`. That contains all chromosomes.

3. Rename chromosomes/contigs to something reasonable. In our case the names also contain descriptions. We converted `.fna` file to `.2bit` file with command `faToTwoBit` and then back to `.fna` with `twoBitToFna` command. This process removes descriptions in chromosome names.

4. Crate a new directory `malGlo<version>`, in our case `malGlo1`, in your `/gbdb` directory and put there the `.fna` file.
 
4. Prepare genome files: 
```
    cd /gbdb/malGlo1
    faToTwoBit GCF_000181695.1_ASM18169v1_genomic.fna Malassezia_globosa.GCF_000181695.1.dna.chromosome.A.2bit
    hgFakeAgp -minContigGap=1 GCF_000181695.1_ASM18169v1_genomic.fna Malassezia_globosa.GCF_000181695.1.dna.chromosome.A.agp
    checkAgpAndFa Malassezia_globosa.GCF_000181695.1.dna.chromosome.A.agp Malassezia_globosa.GCF_000181695.1.dna.chromosome.A.2bit > checkagp.out
    twoBitInfo Malassezia_globosa.GCF_000181695.1.dna.chromosome.A.2bit stdout | sort -k2nr > chrom.sizes
    mkdir -p bed/{chromInfo,gc5Base}
    awk '{printf "%s\t%d\t/my/path/gbdb/malGlo1/Malassezia_globosa.GCF_000181695.1.dna.chromosome.A.2bit\n", $1, $2}' chrom.sizes > bed/chromInfo/chromInfo.tab
```
5. Make sure, you have properly set up `.hg.conf` in your `~/` directory. This file can be found in `/data/.hg.conf` and sets up a connection parameters to database. Then create new db with `hgsql -e "create database malGlo1;" mysql`

6. Run following commands to load basic table structures:
```
 hgsql malGlo1 < /kentsrc/kent/src/hg/lib/grp.sql

 hgLoadSqlTab -notOnServer malGlo1 chromInfo /kentsrc/kent/src/hg/lib/chromInfo.sql /var/lib/mysql-files/chromInfo.tab
```

7. Run these command to set up GC5Base track
```
    hgGcPercent -wigOut -doGaps -file=stdout -win=5 -verbose=0 malGlo1 malGlo1.2bit | wigEncode stdin bed/gc5Base/gc5Base.{wig,wib} 
    hgGoldGapGl malGlo1 Malassezia_globosa.GCF_000181695.1.dna.chromosome.A.agp 
    mkdir html
    mkdir wib
    ln -s $( readlink -m bed ) wib/

    hgLoadWiggle -pathPrefix=/gbdb/malGlo1/wib malGlo1 gc5Base bed/gc5Base/gc5Base.wig
```
8. add species to `hgcentral` database. Look on the other values inserted into the table and description of the tables 
to insert specific values to following tables. Taxonomy ID can be found at https://www.ncbi.nlm.nih.gov/taxonomy
```
hgsql hgcentral -e '
insert into dbDb values ( ... );
insert into defaultDb values ( ... );
insert into genomeClade values ( ... );
'
```
9. Copy any `trackDb.ra` from /kentsrc/trackDb/malGlo/malGlo1/trackDb.ra file

10. Add remove any content and add your GC5Base track.
```
track gc5Base
shortLabel GC Percent
longLabel GC Percent in 5-Base Windows
group map
visibility hide
autoScale Off
maxHeightPixels 128:36:16
graphTypeDefault Bar
gridDefault OFF
windowingFunction Mean
color 0,0,0
altColor 128,128,128
viewLimits 30:70
spanList 5
type wig 0 100
``` 
11. Check if everything is working at http://genomika.compbio.fmph.uniba.sk/cgi-bin/hgTracks?db=malGlo1
You should see default part of the genome that you inserted into `hgcentral.dbDb` table and `GC5Base` track 