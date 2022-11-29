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

translation objects are telling us for transcripts where we have coding sequences and UTR 

REST stands for representational state transfer. It describes how one system can communicate state with another

respect the FAIR principles!

send a command with datayouwant (datayouwant is endpoint)

send a message back with data in structured computer readable format

Enselb Rest
permit acces to Ensembl dsets
(Perl API more extensive)

rest is representational state transfer: how one system can communicate state with another

language-agnostic (meaning that you can express requests in with multiple languages)
 
endpoint is a particular output that you can gent iven an input
 
endpoint is the "handle"fo your data, I think
 
```
http://rest.ensembl.org/lookup/id/ENSG00000157764?expand=1;phenotypes=1

                                                  ---------------------| options parameters
                       ---------------------------| endpoint (with parameter)
-----------------------| server url
```

* the ENSG00000157764 is the input
* the ? marks the start of options
* the ; separate different options
 
you have to include everything with : (that is the input var, mandatory)
 
you have status codes  to check operation:
200 Ok             success.                                     GO on
400 Bad request,   If you jave JSON as response Content-type or accept, you will find the reason within the JSON
403 Forbidden,     You sent too manu requestis (max 15/second). Wait and retry.
404 Not found.     Badly formatted request,                     check your URL
408 Timeout.       Request was not processed in time.           Wait and retry later
429 Too many reqs. You have been rate-limited                   Wait and retry, looking to X-Ratelimit-{Reset,Limit,Remaining} headers
503 Service unava. service is temporarily down                  Retry after a pause
 
 
get method you have an ID

post you have a set object
 
rate limiting: 55000 request per hour (15 per seconds)
