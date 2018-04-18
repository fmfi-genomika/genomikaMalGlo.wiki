The process here is rather straightforward, simply take your reference genome sequence and run the following commands:

```
cd /gbdb/your_organism/repeatMasker

binqsub "RepeatMasker -xsmall reference.fna -species X"

hgLoadOut your_organism reference.fna.out
```

The track should now be loaded and available in the browser.

Note that in the last command, use the general name of the organism (if you are working on malGlo1 for example, use only malGlo)