* RDF: data model per lo scambio dei dati. Molto buono con metadati e dati con struttura.

* Sparql: linguaggio per estrarre informazioni dagli RDF

* Virtuoso: software complesso che permette di gestire, mettere su internet, e interrogare database contenenti RDF

Scriviamo una query con _sparql_ e la diamo a _virtuoso_ per estrarre informazioni interessanti da un _RDF_

# File ttl
Ttl è uno RDF format, e sta per turtle, ovvero per Terse RDF triple language.
Il modo in cui i file vengono scritti in ttl è simile al linguaggio sparql

# RDF data model

Nasce per descrivere il metadato
Adesso è usato per descrivere relazioni e dati insieme
Lo fa usando delle "frasi" chiamate "triple". 
Una tripla e'una cosa descritta da tre entità: I due oggetti che sono in relazione e la relazione stessa.

  |   |   |  
-- | -- | -- | --
RDF | subject | predicate | object
JSON | object | property | value
spreadsheet | row id | column name | cell
data.frame | key | variable | measurement
data.frame | key | attribute | value

