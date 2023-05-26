`cd /DATA/SCRATCH/haymele/`  
`curl -o blastplus.tar.gz https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/2.13.0/ncbi-blast-2.13.0+-x64-linux.tar.gz`  
`curl 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=protein&rettype=fasta&id=ACI68010.1' >SALSA_B5XAZ0.faa`  
`esearch -db sra -query "txid1476529[Organism:exp] AND biomol_rna[prop]" | esummary | xtract -pattern DocumentSummary -element Run@acc | perl -ne 'chomp; print "$_ ";' > cyclostomata_rna_runs.nvl`  
`ncbi-blast-2.13.0+/bin/tblastn_vdb -query SALSA_B5XAZ0.faa -db cyclostomata_rna_runs -seg no -comp_based_stats 0 -outfmt 11 -out SALSA_sra_matches.asn`  
`ncbi-blast-2.13.0+/bin/blast_formatter_vdb -archive SALSA_sra_matches.asn -outfmt 6 -max_target_seqs 5`  
`ncbi-blast-2.13.0+/bin/blast_formatter_vdb -archive SALSA_sra_matches.asn -outfmt 6 | cut -f 2 > SALSA_sra_sequids.txt`  
`ncbi-blast-2.13.0+/bin/blast_vdb_cmd -db cyclostomata_rna_runs -entry_batch SALSA_sra_sequids.txt -out matched_reads.fna`  
