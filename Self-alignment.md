Requirements: lastdb, lastal, convert-maf, python3, pslToChain, perl, hgLoadChain
***
All steps, except 2, were processed in few seconds. Step 2 was running few minutes.
***
# Steps:
### #1
Prepare sequence for subsequence alignment.
<br>Run cmd:
	`lastdb genome.fa genome.fa`

### #2
Find local sequence alignments and save into MAF format
parameter -E maximum expected alignments per square giga (1e+18/D/reSize/numOfStrands)
<br>Run cmd:
	`lastal genome.fa genome.fa -E 1e-20 > self.maf`

### #3
Convert MAF format into tabular format PSL
<br>Run cmd:
	`convert-maf psl self.maf > tmp.spl`
	
### #4
From table (format PSL) filter out rows under length (in bp) and under threshold (in percentage). output file is generated with filename selfal**length**_**threshold**.psl:
<br>Run cmd (e.g.):
	`python3 filter_psl.py length threshold input_file`
You can find script filter_psl.py in (TODO) folder.	

### #5 
Convert PSL format into CHAIN format
<br>Run cmd:
	`pslToChain pls_file outputfilename.chain`
	
### #6
Fix bad coordinates on reverse strand.
<br>Run cmd:
	`perl -lane 'if ($F[0] eq "chain" && $F[9] eq "-") { ($F[10],$F[11]) = ($F[8]-$F[11], $F[8]-$F[10]); print join(" ", @F) } else { print }' selfal100_90.chain > selfal.chain`

### #7 
Insert chain table into database
<br>Run cmd:
		`hgLoadChain database trackName chainfile`
		
### #8
Insert track into trackDB.ra. change TRACKNAME and DATABASE.

<br>template:
<br>`track TRACKNAME`
<br>`shortLabel Self aln >90%id`
<br>`longLabel Self alignments with length >100bp, identity >90%`
<br>`group varRep`
<br>`type chain DATABASE`

### #9
Reload all tracks.
From /kentsrc/trackDb/
<br>Run cmd:
	`make alpha`

### #10
Check if tracks are added in "[genomika](genomika.compbio.fmph.uniba.sk)", you should see new tracks in group _Variation and Repeats_.
