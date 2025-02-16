
You can add ` --write_genetrees`  and/or `--write_msas` to your main nextflow command line to write the gene trees (in extended newick format NHX) at each taxonomic level for each gene family (rootHOG). For each tree/MSA there are a few iteration related to trimming MSA and removing rouge sequences based on species overlap. 


```
nextflow run FastOMA.nf  --input_folder in_folder --output_folder myresult  --write_genetrees --write_msas
```

Note that activating this option will results in writing (hundred) thousands of files, which will be problematic for many systems specially when your inputs are >100 species.

Note that fastOMA uses a subsampling procedure so you will not be able to see all genes in the trees. However you can set  `--nr_repr_per_hog ` to a very large value like 10000  (default 5) to have more genes in the trees. Changing this argument make fastOMA very slow. 

Under the hood, nextflow will run this `fastoma-infer-subhogs`
```
fastoma-infer-subhogs  --input-rhog-folder a  --species-tree species_tree_checked.nwk   --output-pickles pickle_hogs   -vv   --msa-filter-method col-row-threshold   --gap-ratio-row 0.3   --gap-ratio-col 0.5   --number-of-samples-per-hog 5   --gene-trees-write
```


```
$ls 
 HOG_D0116944_Alveolata_it2_rec.nwk         HOG_D0116944_Eukaryota_it1-rep.tsv.gz      HOG_D0116944_Eukaryota_it2_rec.tsv
HOG_D0116944_Alveolata_it1.nwk         HOG_D0116944_Alveolata_it2_rec-rep.tsv.gz  HOG_D0116944_Eukaryota_it1.tsv             pickle_hogs
HOG_D0116944_Alveolata_it1-rep.tsv.gz  HOG_D0116944_Alveolata_it2_rec.tsv         HOG_D0116944_Eukaryota_it2_rec.nwk         species_tree_checked.nwk
HOG_D0116944_Alveolata_it1.tsv         HOG_D0116944_Eukaryota_it1.nwk             HOG_D0116944_Eukaryota_it2_rec-rep.tsv.gz
```



```
$ head HOG_D0116944_Alveolata_it2_rec.tsv 
id	hogid	hog_size	representative_size	enabled
tr|A0DYK5|A0DYK5_PARTE||PARTE||1011031560	HOG_D0116944_sub10008	1	1	True
tr|Q3SEM8|Q3SEM8_PARTE||PARTE||1011038922	HOG_D0116944_sub10004	1	1	True
tr|A0DLB9|A0DLB9_PARTE||PARTE||1011027375	HOG_D0116944_sub10011	1	1	True
tr|Q8I719|Q8I719_PLAF7||PLAF7||1076003050	HOG_D0116944_sub10001	1	1	True
tr|Q3SEM0|Q3SEM0_PARTE||PARTE||1011038919	HOG_D0116944_sub10006	1	1	True
tr|Q3SEM1|Q3SEM1_PARTE||PARTE||1011038920	HOG_D0116944_sub10014	1	1	True
tr|Q3SEN9|Q3SEN9_PARTE||PARTE||1011038928	HOG_D0116944_sub10007	1	1	True
tr|Q3SEP0|Q3SEP0_PARTE||PARTE||1011038929	HOG_D0116944_sub10023	1	1	True
tr|Q3SEP4|Q3SEP4_PARTE||PARTE||1011038933	HOG_D0116944_sub10026	1	1	True


 $ cat HOG_D0116944_Eukaryota_it1.nwk 
(tr|A0E4Z6|A0E4Z6_PARTE||PARTE||1011033755:0.52811[&&NHX:dist=0.52811:name=tr|A0E4Z6|A0E4Z6_PARTE||PARTE||1011033755:support=1.0],tr|A0DI12|A0DI12_PARTE||PARTE||1011026246:0.44088[&&NHX:dist=0.44088:name=tr|A0DI12|A0DI12_PARTE||PARTE||1011026246:support=1.0],(tr|A0DCJ0|A0DCJ0_PARTE||PARTE||1011024375:0.48513[&&NHX:dist=0.48513:name=tr|A0DCJ0|A0DCJ0_PARTE||PARTE||1011024375:support=1.0],(tr|Q3SEP2|Q3SEP2_PARTE||PARTE||1011038931:0.72892[&&NHX:dist=0.72892:name=tr|Q3SEP2|Q3SEP2_PARTE||PARTE||1011038931:support=1.0],((tr|A0DYK5|A0DYK5_PARTE||PARTE||1011031560:2.52065[&&NHX:dist=2.52065:name=tr|A0DYK5|A0DYK5_PARTE||PARTE||1011031560:support=1.0],(tr|Q3SEM8|Q3SEM8_PARTE||PARTE||1011038922:0.91717[&&NHX:dist=0.91717:name=tr|Q3SEM8|Q3SEM8_PARTE||PARTE||1011038922:support=1.0],tr|A0DLB9|A0DLB9_PARTE||PARTE||1011027375:0.52465[&&NHX:dist=0.52465:name=tr|A0DLB9|A0DLB9_PARTE||PARTE||1011027375:support=1.0]):0.59934[&&NHX:dist=0.59934:name=:support=1.0]):0.04247[&&NHX:dist=0.04247:name=:support=0.388],(tr|Q8I719|Q8I719_PLAF7||PLAF7||1076003050:0.64396[&&NHX:dist=0.64396:name=tr|Q8I719|Q8I719_PLAF7||PLAF7||1076003050:support=1.0],(tr|H3GU80|H3GU80_PHYRM||PHYRM||1006008339:0.89559[&&NHX:dist=0.89559:name=tr|H3GU80|H3GU80_PHYRM||PHYRM||1006008339:support=1.0],(tr|H3GFR0|H3GFR0_PHYRM||PHYRM||1006003691:0.58276[&&NHX:dist=0.58276:name=tr|H3GFR0|H3GFR0_PHYRM||PHYRM||1006003691:support=1.0],tr|H3GD22|H3GD22_PHYRM||PHYRM||1006002759:0.82969[&&NHX:dist=0.82969:name=tr|H3GD22|H3GD22_PHYRM||PHYRM||1006002759:support=1.0]):0.32692[&&NHX:dist=0.32692:name=:support=0.996]):0.45187[&&NHX:dist=0.45187:name=:support=1.0]):0.33745[&&NHX:dist=0.33745:name=:support=1.0]):0.15517[&&NHX:dist=0.15517:name=:support=0.948]):0.08763[&&NHX:dist=0.08763:name=:support=0.252]):0.10003[&&NHX:dist=0.10003:name=:support=0.335]):0[&&NHX:dist=0.0:name=:support=1.0];

 $ 

```
after printing the tree, make sure you remove $ at the end.
For visualising the tree you can use beta.phylo.io. Note that you should use the extended newick format (a.k.a nhx)

<img width="400" alt="Screenshot 2024-07-31 at 3 02 43 PM" src="https://github.com/user-attachments/assets/09a7d687-e03a-4044-9bcc-0f95f9e908a4">

Output

<img width="400" alt="Screenshot 2024-07-31 at 3 04 29 PM" src="https://github.com/user-attachments/assets/ccef61f3-1e01-4f52-92b0-73fb81443298">


## how we run mafft

```
 $ top -n 1  -u smajidi1   | grep mafft
 1378787 smajidi1  20   0    5752   3456   2688 S   4.8   0.0   0:00.01 
/bin/bash miniconda/bin/mafft
 --auto --randomseed 1234 --amino --anysymbol --thread -1 
/tmp/tmppu0lhz50/sequences.fa                     

```