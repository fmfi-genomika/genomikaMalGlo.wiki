## Input data

We downloaded the genomes of the strains [CBS7874](https://www.ncbi.nlm.nih.gov/genome/701?genome_assembly_id=245736) and [CBS7990](https://www.ncbi.nlm.nih.gov/genome/701?genome_assembly_id=245734)

## Processing

After unpacking, run C-Sibelia on every strain and reference as

`C-Sibelia reference.fna strain_X.fna -v variant_strain_X.vcf`

Next, sort the chromosome blocks in the resulting .vcf file (tabix needs continuous blocks, otherwise it fails)

`sort -k1,1 -k2,2g variant_strain_X.vcf > variant_strain_X.new.vcf`

Compress to .gz

`bgzip variant_strain_X.new.vcf`

Run tabix for every strain:

`tabix -p vcf variant_strain_X.new.vcf.gz`

Move the resulting files to some viable location, e.g.

`mv variant_strain_* /gbdb/your_organism/strain_difference`

## Adding track to database

Now we need to create tables in the database

`hgsql your_organism`

Inside hgsql, run the following for each strain you compare to:

```
CREATE TABLE strain_X (fileName varchar(255));
INSERT INTO strain_X VALUES ('/gbdb/your_organism/strain_difference/variant_strain_X.new.vcf.gz');
```

Note: it might be possible to create a composite track, eliminating the need for several tables in the database. We were however unable to do so. If you want to give it a try, read up on how composite tracks work [here](https://genome.ucsc.edu/goldenpath/help/trackDb/trackDbHub.html#compositeTrack).

## Adding track to browser

For each strain, create an entry in the trackDb.ra:
```
track strain_X
shortLabel X
longLabel Difference of reference (strain_REF) against strain_X strain
visibility hide
type vcfTabix
group varRep
```

do `make alpha` and the tracks should be available in the browser.
