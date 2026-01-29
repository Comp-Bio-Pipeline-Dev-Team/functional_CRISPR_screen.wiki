When providing your own sgRNA fasta file, the following sequence name convention is required for reports and summary tables to be properly generated:

\>_geneName_**_**_guideSequence_**_**_strandInfo_**_**_exonLocation_

Notice underscores (`_`) are used as a delimiter so avoid using underscores in any of the fields.

For example, if the following guide sequence added to a fasta file is: CTGACACAATCATATAACTG and it is a guide associated with the gene ZBED6 and the guide targets the first exon of the gene.  The fasta header might look like the following:  

`>ZBED6_CTGCCCACTTTCTAAAATCG_antisense_exon1`

The use of hyphens (`-`) and periods (`.`) in a gene name is allowed, just no underscores (`_`).  The following 3 fasta headers and corresponding sequences would all be fine for the pipeline.  
```   
>WI2-2373I1.2_AACTACTGGACGTTCGCGGG_sense_exon3
AACTACTGGACGTTCGCGGG
>FPGT-TNNI3K_TAATACTCACAGGTGTAAGG_antisense_exon10
TAATACTCACAGGTGTAAGG
>FPGT-TNNI3K_TGGAGCTGATATGAATCTAG_sense_exon13
TGGAGCTGATATGAATCTAG
```



