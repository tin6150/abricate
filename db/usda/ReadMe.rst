

this dir has a db of human relevant VFDB that USDA found to be of interest for outbreak analysis.
2025.09.26

cp /mnt/c/tin/dataCache/stec_usda_Env_EcO157/Carter_DB/Ec\ virulence\ genes.fasta  ./sequences
# sequences should be the file that Abricate looks for.
# db usda should become the database name.


# see email from Michelle Carter 2025.08.19
Ecoli O antigen H antigen genes and selected virulence genes
	From <https://mail.google.com/mail/u/0/#search/carter/FMfcgzQcpKmXTTwpjpGrNHlJGjxKPBbh> 

She provided fasta+GenBank file for VFG that can be added to VFDB when running abricate to see if there are hits.
	cached:   tin@wombat:/mnt/c/tin/dataCache/stec_usda_Env_EcO157/Carter_DB



~~

cat sequences | grep '^>' > usda_gene_list.txt
# compare them against abricate's vfdb.
# well, run separately, even if name overlaps would still see the result here.

