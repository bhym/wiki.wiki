rest api di default accede all'ultima versione (i ngenerale version.rest.ensembl.org permette di accedere alla version corrispondente)
ensembl data model matches biology

lil bit of ontologies

DNA has promoters and enhancers
pre-mRNA has exon and introns
mRNA has 5'utr, ORFs, and 3'UTR
proteins has X

feature: anything mapped to genomes
feature have a defined location on the genome
start and end are always plotted on the forward stran

exon is a feature
a set of exon make a transcript feature
a set of alternatively spliced transcripts (transcripts that share exons) is a gene

translation is not a feature because they do not directly map on the genome
they are interpretation of another objects (transcripts)
translation objects are telling us for transcirpts where we have coding sequences and UTR 

REST stands for representational state transfer. It describes how one system can communicate state with another
respect the AIR principles!

send a command with datayouwant (datayouwant is endpoint)
send a message back with data in structured computer readable format

Enselb Rest
permit acces to Ensembl dsets
(Perl API more extensive)

GET # ?
/  # terms separated by slashes
: #parameters