hmm pros:
full statistical inference that accounts fro uncertaintiy
profule mhh use more information

prop of my target sequence (t) match my query given some sort of model of momology and the database

you can also cal nonmonology and odds ratio

p(t|H) #match because of hom
p(t|R) #match because noise

log(OR)

and we insert the optimal/best alignemtn (pi0)

log(p(t,pi0|H)/p(t|R))

hnner takes all alignment and calculate the log-odds ratio summer over them.

HMMer
assignconsensus: if occupancy>50%  in column, that is consensus (also for indels)
weight in the logo is adjusted based on the known general frequency of aa 
within the logo you can accept also aas you are not seeing within the MSA if they are compatible with the prior

insertions and deletions tends to go into looops
blast-like has finite gap opening/extension regardless of the position.
